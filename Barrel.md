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

When a barrel is full, its display number will turn yellow. As of version 0.2.0, a bar indicating how full the barrel is is displayed behind the number. Barrels provide comparator output corresponding to how full they are.

## As an Item

When broken, barrels retain their contents. A barrel can be combined with chests in an anvil to increase its storage space. Each chest adds 29 additional stacks of capacity to a barrel. Up to an entire stack of chests can be applied at once.

If an empty barrel is broken, its item isn't remembered and can be set again once placed.

<p align="center">
    <img src="https://i.imgur.com/16d6822.png" alt="Upgrading a barrel in an anvil" height="300px"/>
</p>

A barrel's maximum capacity is currently 16,777,216 stacks, in case you somehow end up needing that.

## Recipe

<p align="center">
  <img src="https://i.imgur.com/XrfzdNy.png" alt="Wood planks, Iron ingot, Wood planks / Chest, Paper, Chest / Wood planks, Iron ingot, Wood planks"/>
</p>