Stockpile has a flexible upgrade system which is currently only used by
[item barrels](Item-Barrel).

## Upgrade Types

### Capacity

**Capacity** and **double capacity** upgrades add a fixed number of space to
a barrel, increasing its capacity beyond 32 stacks.

### Multiplier

**Multiplier** and **double multiplier** upgrades multiply the current capacity
of a barrel by a fixed factor (2x and 4x by default, respectively).

### Trash

**Trash** upgrades allow barrels to accept items beyond their maximum capacity,
only to delete them immediately.

## Applying Upgrades

To apply an upgrade, use it on the desired block. A status message will appear
on-screen describing the current upgrade configuration for the selected block.

Some upgrades conflict with each other. Hold a conflicting upgrade while a
barrel is selected, and the conflicts will be highlighted in red.

## Removing Upgrades

The **screwdriver** removes upgrades in the reverse order they were installed
in. Hovering over a block with a screwdriver will show the next upgrade to be
removed. Using the screwdriver on the block will remove the upgrade and return
the item if one is available.

Sometimes, upgrades can't be removed. This is because their features are in
use and would result in some kind of loss of data if they were removed in the
current state.

For example, consider a full barrel with a multiplier upgrade (which stores
64 stacks). Removing that multiplier upgrade without first emptying the barrel
would delete 32 stacks.

Removal order may be configurable in the future.
