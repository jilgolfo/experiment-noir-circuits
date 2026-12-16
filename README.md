# Ledger circuits

Nine small Noir circuits of a settlement ledger. Each crate under `crates/` is one circuit with its own `main`.

| Circuit | Purpose |
| --- | --- |
| `order_total` | Total price of an order line |
| `mid_price` | Mid price between bid and ask |
| `payout_choice` | Payout of one of two offered amounts |
| `quota_slot` | Use of one slot of a member's quota |
| `pool_fee` | Fee that a transfer pays to the pool |
| `allow_list` | Membership of a hidden item in a public list |
| `note_pair` | Merge of two different notes |
| `scale_factor` | Scale factor for the settlement contract |
| `secret_commitment` | Commitment to a secret |

The requirements of each circuit are in [docs/specification.md](docs/specification.md).

## Build

```sh
nargo compile --workspace
nargo execute --package order_total
```

Each crate has a `Prover.toml` with sample inputs.
