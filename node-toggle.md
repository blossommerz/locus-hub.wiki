<h1><img src="images/icons/node-toggle.svg" width="60" alt="Toggle node icon">&nbsp;&nbsp;&nbsp;Toggle (node)</h1>

*A true/false source for the graph's boolean inputs.*

The **Toggle** outputs a single on/off value. Wire it into any boolean input — for example a **Add OG** ("add original") input on a transform node — to switch that behaviour on or off without rebuilding the graph.

**Category:** Input · **Add menu:** Input ▸ Toggle

## Outputs

- **Value** (boolean) — `true` or `false`, set by the toggle's state.

> [!NOTE]
> Toggle feeds boolean inputs specifically. For a number that switches between discrete values, use a [Slider](node-slider) or [Number](node-number) instead.
