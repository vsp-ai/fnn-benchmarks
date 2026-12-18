# FNN benchmarks

Benchmark instances for PlaJA: JANI models with NN policies, and on some branches FNN policies and reference results.

## Branches

| Branch | Content | PlaJA branch |
|---|---|---|
| `socs26` | The 33 SOCS26 instances with NN teachers, FNN policies, `index.csv` and reference results, in the new format (policy interface and property inside the model). | `SOCS26-fnn-verification` |
| `icaps27` | The 33 instances of the ICAPS27 paper (the SOCS26 instances) with their NNs and the 177 FNNs the paper verifies. | `ICAPS27-effective-fnn-verification` |
| `dev-new-instances` | `icaps27` plus 12 Autobahn and 3 TWL-batch instances with an NN teacher and FNN policies; an alternative to `icaps27`. | `dev-pred-refinement` |
| `master` | The SOCS26 paper version in the old format. | The SOCS26 paper code (`stable/fnn2026` on GitHub) |

## Domains

Each instance has an initial condition, a goal and an unsafe condition over bounded integer variables (reach-avoid).

- **Beluga** (`beluga_<racks>_<lines>_<items>`): items from a Beluga aircraft are stored in racks, which are queues, and
  delivered to production lines on request. Unsafe: adding an item to the one rack with limited capacity beyond its limit.
- **Blocksworld** (`blocksworld_<ca|ci>_<blocks>_<table limit>`): stacking blocks; a move fails with probability 0.5 and
  then raises the cost of the block. Unsafe: more blocks on the table than the limit. `ca`: the costs are policy inputs, `ci`: they are not.
- **Transport** (`transport_<packages>_<locations>`): a truck on a line brings every package to a warehouse at one end.
  Unsafe: crossing the bridge to the warehouse with more than one package, or driving away from it loaded.
  **Transport Feat.** (`transport_feat_...`) adds the input "number of packages behind the truck".
- **One-Way Line and Two-Way Line** (`owl_...`, `twl_...`, `<packages>_<locations>`): deliver all packages with a
  truck that accelerates and decelerates (maximum velocity 3); in OWL it only moves forward. Unsafe: driving so fast
  that the truck would pass the end of the line. `det`: deterministic. `icy-fixed`: location 3 is icy (the truck slips
  with probability 0.1) and a moving loaded truck loses a package with probability 0.1.
  `park`: the truck may park for good at the destination; `nop`: no parking.

## Policies

Goal and failure rates (%G, %F) of the best NN and the best FNN of each instance (highest %G, then lowest %F), as the
range over the instances of a domain. From `reference.csv`.

| Domain | Instances | Best NN %G | Best NN %F | Best FNN %G | Best FNN %F |
|---|---|---|---|---|---|
| Beluga | 3 | 97.7–100 | 0–<0.1 | 95.3–100 | 0–1.4 |
| Blocksworld | 6 | 98.5–100 | 0–<0.1 | 98.9–100 | 0–<0.1 |
| Transport | 3 | 100 | 0 | >99.9–100 | 0 |
| Transport Feat. | 3 | 100 | 0 | 100 | 0 |
| OWL det | 3 | 100 | 0 | 100 | 0 |
| OWL icy-fixed | 6 | 95.6–96.6 | 0–4.4 | 96.4–96.6 | 0–3.6 |
| TWL det | 3 | 99.9–100 | 0 | >99.9–100 | 0 |
| TWL icy-fixed | 6 | 98.5–100 | 0–0.8 | 99.3–100 | 0–0.3 |
