# Regular polygons & the compass-and-straightedge principle

*Why only certain regular polygons can be built exactly in Locus, and what that means for a regular-polygon feature.*

Locus's construction canvas is built on one guiding law: nothing should be possible here that a compass and straightedge couldn't do by hand. That principle is what keeps every shape you make exact and honestly constructible. It also has a surprising consequence for regular polygons — the shapes with all sides and all angles equal.

## Not every regular polygon can be built

There is no compass-and-straightedge construction for a regular polygon with an arbitrary number of sides. Some are perfectly constructible; others are provably impossible, no matter how clever the steps. This isn't a limitation of the software — it's a fact of classical geometry, settled long ago.

The rule that decides which is which is known as the **Gauss–Wantzel theorem**. A regular polygon with *n* sides can be constructed exactly when *n* is a power of two multiplied by a product of **distinct** Fermat primes. The known Fermat primes are 3, 5, 17, 257, and 65537. The word *distinct* matters: each Fermat prime may appear at most once.

## Which small polygons work

Among the smaller polygons, these are constructible:

3, 4, 5, 6, 8, 10, 12, 15, 16, 17, 20, 24, 30, 32, 34, 40, 48, 51, 60, 64.

And these are **not** constructible:

7, 9, 11, 13, 14, 18, 19, 21, 22, 23, 25, 26, 27, 28.

The impossible cases are worth a second look, because some are surprising. A regular **9-gon** can't be built — 9 is 3×3, which repeats a prime, and the rule demands distinct ones. For the same reason a **25-gon** (5×5) and a **27-gon** (3×3×3) are out. Meanwhile a 15-gon works, because 15 is 3×5 — two *different* Fermat primes.

## How the constructible ones are built

Every constructible regular polygon is assembled from a small set of building blocks plus one repeatable trick.

The building blocks are the polygons you can construct directly: the equilateral triangle, the square, the regular pentagon, the hexagon (whose side length equals its radius), the 15-gon, and the 17-gon. The trick is **doubling**: bisecting each arc of a polygon turns an *n*-sided figure into a *2n*-sided one. Starting from a triangle and doubling gives 6, 12, 24, 48; from a square, 8, 16, 32, 64; from a pentagon, 10, 20, 40; and combinations of the blocks produce the rest. That's the whole family — nothing else is reachable.

## What this means for a regular-polygon feature

Because of all this, a "give me a regular *n*-gon" feature in Locus can't be a free number box that accepts anything. To stay true to the compass-and-straightedge law, it can only offer the side counts that are genuinely constructible — the list above and their larger doublings — and it must decline the impossible ones like 7, 9, and 11 rather than fake them with an approximation. Approximate polygons would look right but wouldn't be exact, and exactness is the point.

If you need a shape with a side count that isn't constructible, the honest route is a different tool — placing the corner points yourself and joining them, which makes no claim of classical exactness.

> [!CAUTION]
> **Confirm against the build**
> The specifics of the regular-polygon tool — where it lives, how you pick the side count, and exactly which counts it offers — should be verified against your current build. Treat the mathematics above as the fixed principle and the interface as the thing to confirm.
