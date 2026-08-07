# Input nodes

*Sources that feed values into the graph — numbers, switches, colours, and randomness.*

Input nodes have no geometry inputs of their own; they're the **sources** at the upstream end of the graph. You wire their outputs into the parameters of everything downstream, and because the graph is live, changing a source updates the whole chain.

- **[Slider](node-slider)** — a draggable number you can plug into many inputs at once.
- **[Number](node-number)** — a fixed numeric constant; click to type a new value.
- **[Toggle](node-toggle)** — a true/false source for boolean inputs.
- **[Color](node-color)** — an RGBA colour, output as a vector; tint a Preview's Fill or Stroke.
- **[Random](node-random)** — a seeded random value, as one number or a per-point field.

See the full [node library](node-library) for the other categories.
