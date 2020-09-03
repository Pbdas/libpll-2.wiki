Passing `PLL_ATTRIB_LIMIT_MEMORY` as an attribute to `pll_partition_create` enables CLV management. This is a feature which allows the user to set how many CLVs a partition should keep in memory at any one point.

## Usage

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
- (optional) `strat_data_dealloc` deallocate any data that is specific to the replacement strategy. (the CLV manager struct has a void* that the replacement strategy can use to keep track of additional information)

