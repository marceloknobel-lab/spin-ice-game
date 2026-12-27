# spin-ice-game

Game based on the spin-ice rules on artificial magnetic lattices, created by Marcelo Knobel.
Play it at: https://marceloknobel-lab.github.io/spin-ice-game/

## How to play
- **Repair:** flip nanomagnets until no forbidden charges remain.
- **Falling Spins:** Tetris-like. Drop spins, complete plaquettes
  and avoid creating monopoles.
- **Duel:** take turns placing spins, against a friend or the
  computer. Whoever creates a monopole loses.

In the easy setting, forbidden charges appear as blue (positive) and red
(negative) clouds, and Dirac strings can be shown in the repair mode. In the
hard setting, you have to find them yourself.

## The physics
In water ice, each oxygen atom has two hydrogen atoms close to it and two
farther away. Many configurations satisfy this rule. In
materials known as spin ices, magnetic moments obey an analogous rule:
on each tetrahedron, two point in and two point out.

In artificial spin ice, elongated magnetic islands are made by
lithography. Because of its shape, each island behaves as a single spin
pointing in one of the two directions along its axis. Since not all
interactions can be satisfied at the same time, the system is frustrated.

## Rules and charges
Each arrowhead adds +Q to a vertex and each arrow tail adds -Q.

| Lattice | Islands per vertex | Allowed charge |
|---|---|---|
| Kagome | 3 | ±Q |
| Square | 4 | 0 |
| Triangular | 6 | 0 |
| Shakti | mixed | ±Q (odd) or 0 (even) |

## Simplifications
- All allowed configurations count equally. In real arrays their energies
  may differ (in square ice, for example).
- Vertices with a forbidden charge are called "monopoles". In the 
  literature, an emergent monopole is defined by the change in charge
  relative to the background (±2Q), not only by breaking the ice rule.
- The triangular lattice is a playful extension of the rule.
- Boundary islands stick out so that every vertex is complete.

## Further reading
- R. F. Wang et al., Nature 439, 303 (2006). doi:10.1038/nature04447
- S. H. Skjærvø et al., Nature Reviews Physics 2, 13 (2020).
  doi:10.1038/s42254-019-0118-3
- https://en.wikipedia.org/wiki/Spin_ice
- E. Mengotti et al., Nature Physics 7, 68 (2011). doi:10.1038/nphys1794
