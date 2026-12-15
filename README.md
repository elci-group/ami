# Ami

Ami is an addressable-market research prototype. Its Rust sources explore how to connect a software project's capabilities to recorded demand and assess how much change a proposed extension would require.

## Code map

- [Capability frontier](src/frontier.rs): identifies existing, latent and reachable capabilities with supporting rationale.
- [Demand evidence](src/demand.rs): looks for demand signals in the project's GitHub issues. No matching issue means no evidence was found; it is not evidence of demand or lack of demand.
- [Transformation distance](src/transformation.rs) and [trajectory](src/trajectory.rs): use Git diffs as heuristic measures for individual changes and commit sequences.
- [Decision gates](src/gates.rs): record what was evaluated and what remains unverified.

## Current checkout

The root contains Rust modules and a lockfile, but no `Cargo.toml` or executable entry point. This checkout does not provide a standalone Cargo build or runnable CLI. [The Padagonia configuration example](padagonia.toml.example) documents the prototype's local research-store interface.
