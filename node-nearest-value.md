<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Nearest Value

< Previous: [Series](node-series) | Next: [Collect](node-collect) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-nearest-value.png" width="60" alt="Nearest Value node icon">&nbsp;&nbsp;&nbsp;Nearest Value (node)</h1>

*Snap a number to the closest entry in a list, and report which entry it was.*

**Category:** [Data](nodes-data) | **Add menu:** Data > Nearest Value

## Inputs

- **Values** (any): the list of entries to choose from. A single number counts as one entry rather than none, so a half-wired graph still behaves.
- **Target** (any, editable): the number being snapped. It takes a number, a list or a field, and the outputs follow whatever shape it has.
- **Tolerance** (number, editable): how close to the best match still counts as equal (default 0).
- **Tie** (any, editable): which of several equal entries to take, as a 0 to 1 choice (default 0).
- **Random Ties** (boolean): when on, a tie is settled at random per site, with Tie read as the seed.

## Outputs

- **Index** (any): which entry won, addressing the list **as given** rather than a sorted copy.
- **Value** (any): that entry itself.

## Ties, and why there is a control for them

Two entries can sit the same distance from the target, and a node that quietly
took the first would make a pattern with a visible bias in it. So the choice is
yours to make:

- **Random Ties on**: each site settles its own tie at random, seeded from Tie, so
  a field of sites does not all break the same way.
- **Random Ties off**: Tie is a manual 0 to 1 choice and every tie goes the same way.
- **A wired Tie overrides both**, so a field can decide it per site.

**Tolerance widens what counts as a tie.** With it at 0 only an exact draw is a
tie; raise it and entries within that distance of the best match are treated as
equal, which is how you stop a hair of rounding from deciding the answer.

< Previous: [Series](node-series) | Next: [Collect](node-collect) >

## Related

- [Series](node-series): a quick way to build the list of values.
- [Math](node-math) | [Compare](node-compare): the other number nodes.
- [Item at Index](node-item-at-index): using the Index output to address another list.
