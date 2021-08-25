# Intro

One of the fundamental units in this editor is the id. An id is just a number, starting at 0 and counting up, to distinguish items. At its core the id manager merely keeps an array of items and notifies those items of their index in the array. If the items were permanent then this would be a simple task, but we want the ability to delete items so this gets a little complicated.

# Erasing

Erasing an item creates a hole in the items array, and that is not acceptable. We want our items to be densely identified. As such we need to fill the hole introduced by erasing an item. This is what the `preErase` and `flushErase` do.

When an item is `preErase`-d it is removed from the item array and a hole is introduced. Nothing further happens, the reason this is a separate step is to allow erasure of multiple items before filling in the holes and ensuring that ids are densely assigned.

Calling `flushErase` fills in the holes introduced by `preErase`. There are two choices here: standard and preserve order. The standard approach grabs items with the highest ids to fill in the holes, resulting in the fewest reassignments of id. Preserving order simply collapses the items array, decrementing the ids of many items but preserving the order of identification. Either way, all the holes are filled after a flush call.

# Usage Notes

Care must be taken with the order of things here. The item ids are considered volatile while the idManager is flushing, so postpone the flush call until after all the items have been processed with whatever process is occurring. Also, make sure to use the set id call to update every place where the id is stored. Normally this would be a job for varManager but varManager itself uses an idManager so id reassigning must be done directly.