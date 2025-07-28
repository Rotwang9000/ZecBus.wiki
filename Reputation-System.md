# Reputation System
The zk-SNARK reputation system lets users prove past bus participations anonymously.
## How It Works
- Generate a commitment `C = hash(viewing_key || salt)`.
- Create a zk-SNARK proof of `n` successful buses using `circom` and `snarkjs`.
- Submit proof to display badges (e.g., “Veteran Rider” for `n ≥ 5`).
## Setup
- Install `snarkjs` and `circom`.
- Run the proof generator in the browser or CLI.
*(To be expanded with circuit details and examples.)*