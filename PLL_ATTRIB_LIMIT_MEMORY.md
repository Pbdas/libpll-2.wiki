Passing `PLL_ATTRIB_LIMIT_MEMORY` as an attribute to `pll_partition_create` enables CLV management. This is a feature which allows the user to set how many CLVs a partition should keep in memory at any one point.

### Usage

### Internals
As it is implemented, this mode adds a layer of indirection when accessing the address of a CLV, which maps from the classical index of a CLV (here `clvid`), to an internal index in the (reduced size) CLV buffer of the partition. This leads to some new terminology:

- a `clvid` works as before, however now they function as *virtual* or **addressable** indices, meaning their CLV buffers may or may not be in memory
- thus, a valid `clvid` can be within the range **[`addressable_begin`, `addressable_end`)** (begin depends on whether we are using tipchar mode)
- each section of the partition's allocated CLV buffer that can hold one CLV is called a **slot**
- if the CLV of a given `clvid` resides in a slot / in memory, it is called **slotted**
- consequently the number of CLVs that can reside in memory concurrently is called the **slottable size**

The CLV manager sets up two array to translate between the two:
- `clvid_of_slot` maps from a given slot ID to the CLV ID that resides in the slot. `PLL_CLV_SLOT_UNUSED` if a slot is not in use
- `slot_of_clvid` maps from a given CLV ID to the slot ID where the CLV resides. `PLL_CLV_CLV_UNSLOTTED` if a CLV is not slotted
 