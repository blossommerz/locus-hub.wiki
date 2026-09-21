<!-- breadcrumb -->
[Home](Home) > [Combine](nodes-combine) > Split (Manual)

< Previous: [Split (Bake)](node-split) | Next: [Intersection Points](node-intersection-points) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-split-manual.png" width="60" alt="Split (Manual) node icon">&nbsp;&nbsp;&nbsp;Split (Manual) (node)</h1>

*Split, but only when its trigger fires - parks the result between pulses, for heavy shatters.*

<p align="center"><a href="images/diagrams/node-split-manual.png"><img src="images/diagrams/node-split-manual.png" width="334" alt="Split (Manual) node diagram"></a></p>

**Category:** [Combine](nodes-combine) | **Add menu:** Combine > Split (Manual)

## Inputs

- **Run** (trigger): a pulse that runs the shatter once. Wire a [Button](node-button) into it and press to recompute.
- **Regions** (region): the regions to shatter, exactly as [Split](node-split) takes them.

## Outputs

- **Region** (region): the shattered faces from the last run, each its own group.

## Why a manual version

The geometry is identical to [Split](node-split) - it produces every disjoint face. The difference is *when* it computes. A full shatter over hundreds of overlapping regions is heavy, and you don't want it re-solving every time an unrelated input twitches.

Split (Manual) waits. It recomputes only when its **Run** trigger pulses, and holds (parks) the previous result the rest of the time. Build the rest of your graph freely, then press the [Button](node-button) when you're ready to pay for the shatter.

For the picture of what the shatter produces, see [Split](node-split).

< Previous: [Split (Bake)](node-split) | Next: [Intersection Points](node-intersection-points) >

## Related

- [Split (Bake)](node-split): the standard version, and the effect diagram
- [Button](node-button): the pulse source that drives Run
- [Regions & booleans](regions-booleans): the booleans overview
