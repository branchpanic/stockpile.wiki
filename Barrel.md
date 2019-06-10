<p align="center">
    <img src="https://i.imgur.com/qLtgWyg.png" alt="Barrel Demo" height="400px"/>
</p>

The Barrel is a simple mass storage container, inspired by the implementations in RedPower/JABBA/YABBA/Storage Drawers/etc. By default, barrels hold 32 stacks of a single item.

## In the World

When you first place down a barrel, you need to right-click it with an item. This sets the stored item of the barrel. Before an item is set, a barrel won't accept items from hoppers or any other item transfer methods.

Right-clicking a barrel will insert the stack you're holding. Right-clicking again will insert as many stacks as possible from your inventory. Left-clicking the front of a barrel will extract a single item, and shift-left-clicking the front will extract an entire stack.

Shift-right-clicking a barrel will toggle its lock state. An unlocked barrel will accept any item when empty, while a locked barrel will only ever accept its current item. Unlocked barrels are marked with an asterisk.

<p align="center">
    <img src="https://i.imgur.com/MNCUx2K.png" alt="A full barrel of cobblestone" height="400px"/>
</p>

When a barrel is full, its display number will turn yellow. As of version 0.2.0, a bar indicating how full the barrel is is displayed behind the number. When broken, barrels retain their contents.

If an empty barrel is broken, its item isn't remembered and can be set again once placed.

Barrels can be upgraded with the various upgrade items Stockpile adds. To apply an upgrade, right-click with it on a barrel.