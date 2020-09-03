Passing `PLL_ATTRIB_LIMIT_MEMORY` as an attribute to `pll_partition_create` enables CLV management. This is a feature which allows the user to set how many CLVs a partition should keep in memory at any one point.

## Internals
### Terminology
As it is implemented, this mode adds a layer of indirection when accessing the address of a CLV, which maps from the classical index of a CLV (here `clv_id`), to an internal index in the (reduced size) CLV buffer of the partition. This leads to some new terminology:

- a `clv_id` works as before, however now they function as *virtual* or **addressable** indices, meaning their CLV buffers may or may not be in memory
- thus, a valid `clv_id` can be within the range **[`addressable_begin`, `addressable_end`)** (begin depends on whether we are using tipchar mode)
- each section of the partition's allocated CLV buffer that can hold one CLV is called a **slot**
- if the CLV of a given `clv_id` resides in a slot / in memory, it is called **slotted**
- consequently the number of CLVs that can reside in memory concurrently is called the **slottable size**

The CLV manager sets up two array to translate between the two:
- `clvid_of_slot` maps from a given slot ID to the CLV ID that resides in the slot. `PLL_CLV_SLOT_UNUSED` if a slot is not in use
- `slot_of_clvid` maps from a given CLV ID to the slot ID where the CLV resides. `PLL_CLV_CLV_UNSLOTTED` if a CLV is not slotted

Now unless there are enough slots for every addressable CLV ID (defeating the purpose of the manager), sooner or later a slot will have to be freed. This is done by a **replacement strategy** which can be set by a user using a set of callback functions. See below for details. Common across all possible strategies is that some CLVs should *not* be replaced at a given moment. In particular, when calculating the CLV of a node, it would be nonsensical to allocate a slot for it by pushing out any CLV that is required for the calculation. Therefore we need to label such CLVs by **pinning** them. For this, the CLV manager maintains an `is_pinned` array, indexed by `clv_id`s.
 
### Replacement Strategies

The CLV manager has the following replacement strategy callback functions:
- `strat_replace(..., clv_id)` gets called when all slots are occupied, and returns a `slot_id` which is now associated with the given `clv_id`
- (optional) `strat_update_slot(..., slot_id, clv_id)` gets called when the manager updates the information associated with a slot
- (optional) `strat_data_dealloc` deallocate any data that is specific to the replacement strategy. (the CLV manager struct has a `data void*` that the replacement strategy can use to keep track of additional information)

By default, the CLV manager uses the Minimum Recomputation Cost (MRC) strategy, which selects the slot reuse based on the subtree size of the slotted CLV (the idea being that larger subtrees will take longer to recompute). To this end this strategy uses the `data void*` to store the recomputation cost of each slot (and the cost of each addressable CLV which this is based on), which it keeps updated using the `strat_update_slot` callback function.

## Usage
The CLV management mode is built to be as transparent as possible, however there is still some code needed to make it work. Here we will go through the additional steps, one at a time. Starting with the creation of the partition:

```C
attributes |= PLL_ATTRIB_LIMIT_MEMORY;
attributes |= PLL_ATTRIB_PATTERN_TIP;
partition = pll_partition_create(taxa_count,           /* tip nodes */
                                 taxa_count - 2,       /* inner nodes / number of CLVs */
                                 states,
                                 sites,
                                 rate_matrices,        /* rate matrices */
                                 2*taxa_count - 3,     /* prob matrices */
                                 rate_cats,            /* rate categories */
                                 taxa_count - 2,       /* scale buffers */
                                 attributes);
```
Note:
- we set the manager flag `PLL_ATTRIB_LIMIT_MEMORY`
- we also set the `PLL_ATTRIB_PATTERN_TIP` flag (currently mandatory if you want to use the manager)
- the `partition_create` call is unchanged with regards to the number of allocated CLVs
With the manager enabled, the second parameter is in fact, in our terminology, the number of **addressable** CLVs. As we do not tell the `partition_create` call how many CLVs we *actually* want to allocate space for, at this point, the **CLV buffer of the partition will be unallocated**.

Because of this, in the very next step we call a function that both sets up the CLV manager, as well as allocates the partition's CLV buffer:
```C
size_t const low_clv_num = ceil(log2(tree->tip_count)) + 2;
pll_clv_manager_init(partition, low_clv_num, NULL, NULL, NULL);
```
Along with the pointer to our partition, this function takes the actual number of slots to be allocated (as well as optional pointers to the replacement strategy callbacks, which default to the aforementioned MRC strategy). In this example we set this number to the theoretical minimum of `log(n) + 2`, where `n` is the number of tips/leaves in the tree.

Currently this also needs to be followed by a call to initialize the default replacement strategy (if used):
```C
pll_clv_manager_MRC_strategy_init(partition->clv_man, tree)
```
Here the tree is passed to the function, as the strategy needs to determine the subtree sizes associated with each CLV.

After this, there is one major change that results from the use of the theoretical minimum of allocated CLVs (`log(n) + 2`), which is that we need to change the way we traverse the tree, as we now need to always traverse into the [largest subtree first](https://pdfs.semanticscholar.org/9d05/f1b0213cf49c5b1f4703041f75067c565da9.pdf).

To this end we supply a (more or less drop-in) replacement function for `pll_utree_traverse`:
```C
pll_utree_traverse_lsf(tree,
                      PLL_TREE_TRAVERSE_POSTORDER,
                      cb_full_traversal,
                      travbuffer,
                      &traversal_size);
```
After this, subsequent functions like  `pll_utree_create_operations` and `pll_update_partials` can be called as usual, without any change required. Note however, that more vigilance is still required if your code is more advanced. For example:
- When using MRC replacement, any topology change requires a recomputation of the subtree sizes (and an update to the MRC cost arrays). See: `pll_utree_set_all_subtree_sizes`
- `partition->clv[clv_id]` will either result in a segfault, or return the wrong CLV (unless you're really lucky), so any CLV accesses need to be indirect, using `pll_get_clv_reading` and `pll_get_clv_writing`. Use with caution.
