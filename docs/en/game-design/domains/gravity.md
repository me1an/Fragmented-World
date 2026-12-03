[Português (Portugal)](../../../pt-PT/game-design/domains/gravity.md)

# Gravity

**ID:** FW-DOM-001 · **Status: Proposal under discussion** · 2026-12-03

Principle: manipulation of local gravitational fields. Identity is changing gravitational acceleration and its effects, not controlling all force or motion. Apparent weight is not mass. No characteristic, ability, formula or catalogue is approved in this document.

![Conceptual gravitational field](../../../../assets/concepts/gravity-field.svg)

## Candidate primitives

| Operation | Representation |
|---|---|
| Attraction | Draw bodies toward a gravitational origin. |
| Repulsion | Push away via an inverse field; fictional rule. |
| Intensification | Increase field intensity. |
| Reduction | Decrease field intensity. |
| Orientation | Change local gravity direction. |
| Compression | Concentrate forces in a region; depends on gradients, not direct material alteration. |
| Neutralization | Counteract gravity in a bounded area. |

Operations may overlap: intensification/reduction are magnitude parameters; orientation changes the vector; attraction/repulsion are radial configurations; compression depends on a gradient; neutralization is compensation. They are not seven independent systems or seven mandatory abilities.

## Limits and boundaries

Does not create or alter mass, teleport, change time, manipulate magnetism or cognition, or guarantee absolute control of motion. Inverse fields are fictional. Range, duration, cost, resistance, target selection, ally/object effects and collision handling are open. Real physical singularities and unlimited destruction are not necessary consequences of the domain.

## Conceptual applications — not approved abilities

| Context | Usage hypothesis |
|---|---|
| Combat | Differential pressure and physical impact via fields; not dependent on moving the boss. Control resistance does not automatically imply damage immunity; damage profile TBD. |
| Defence | Deflect physical projectile trajectories via fields and positioning; does not block all damage. |
| Mobility | Reduce apparent weight or orient one's own fall; no teleportation. |
| Exploration | Interact with slopes, loads and surfaces; respect narrative dependencies. |
| Puzzle | Change effective weight or move an object through gravitational acceleration; do not change its shape. |
| Racing | Manage trajectory, traction and landing via local fields, subject to control limits. |
| Cooperation | Create positioning opportunities for other domains without copying their operations. |

## Mastery and creation

Power: magnitude; Control: direction, precision and stability; Efficiency: cost; Amplitude: extent and targets; Cadence: activation rhythm. Apply approved pillars without approving formulas. Later ability creation may combine primitives within boundaries and requires knowledge, reserve and Resonance under rules to be defined.

## Visual experiment and validation

Open locally [gravity.html](../../../../tools/design-lab/gravity.html). Illustrative 2D vector model only, no game physics, AI, damage, collision or balancing. Change direction, intensity, radial field and displacement resistance; observe the vector applied to a body. Resistance only reduces illustrated displacement, not evidence of boss damage.

Pending: validate actual autonomy against control-resistant bosses, define boundaries and approve primitives before a concrete catalogue. Next domain: Space.

References: [FW-PROP-001](../artifact-domain-boundaries.md), LOG-20261130-120/121/124/125, [mastery and progression](../../systems/skills-mastery.md).
