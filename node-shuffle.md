<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Shuffle

< Previous: [Reverse](node-reverse) | Next: [Shift](node-shift) >

# Node Library

<!-- /breadcrumb -->

# Shuffle (node)

*Reorder a list at random, keeping exactly what it was given.*

**Category:** [Data](nodes-data) | **Add menu:** Data > Shuffle

## Inputs

- **List** (any): the list to reorder.
- **Seed** (number, editable: default 1) - which order you get.

## Outputs

- **List** (any): the same members in a new order.

## What Shuffle is for

**A shuffle keeps exactly what it was given.** Nothing is added, dropped or used twice: the members that went in come out, in a different order. That is what separates it from [Random](node-random), and it is the whole reason the node exists.

Six colors over forty-nine items, drawn at random, is forty-nine independent picks, so some colors come up nine times and some three. Repeat the six out to forty-nine items and shuffle that instead, and you get nine of one and eight of each of the rest, every time. The recipe for spreading a short palette evenly over many items is repeat, then shuffle, rather than a draw per item.

## The seed picks which order

**The same seed always gives the same order**, so a drawing reopens as the arrangement you saw rather than a fresh deal. Nudge the seed to deal again. It is the same kind of seed as everywhere else in the app.

## A member stays whole

The list is reordered by its **members**, not by the loose shapes inside them: a list of grouped tiles shuffles as tiles, each tile staying whole. That is the same member [Item at Index](node-item-at-index) and [List Length](node-list-length) count, so the three agree about what one item is.

< Previous: [Reverse](node-reverse) | Next: [Shift](node-shift) >

## Related

- [Reverse](node-reverse): flip the order instead of scrambling it
- [Shift](node-shift): rotate the order by a set amount
- [Sort](node-sort): reorder by a measured key
- [Random](node-random): draw a value per item, which does not keep the set
- [Lists & collections](lists-collections): how a list travels one wire