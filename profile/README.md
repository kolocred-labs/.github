# KoloCred

Rotating savings circles (Ajo, Esusu, chama, tontine) on Soroban: members contribute a fixed USDC amount each round and one member receives the pot each round. Every on-time contribution becomes part of a member's verifiable savings record, which lenders can read (with the member's consent) as evidence of reliability.

What sets KoloCred apart from other savings-circle apps: the savings record is the product. Each member's on-time contributions are signed and verifiable, and the credit API lets a lender check them only when the member says yes.

## Repositories

| Repo | What it is |
| --- | --- |
| [`kolocred-contracts`](https://github.com/kolocred-labs/kolocred-contracts) | Soroban smart contracts (Rust) |
| [`kolocred-app`](https://github.com/kolocred-labs/kolocred-app) | Mobile app (React Native, Expo) |
| [`kolocred-credit-api`](https://github.com/kolocred-labs/kolocred-credit-api) | TypeScript service (Fastify, PostgreSQL) |

## Contributing

Every repo has a `CONTRIBUTING.md` and a `HANDOFF.md` that says what is being worked on now. Issues with acceptance criteria open as each milestone lands; start with one labelled `good first issue`.

## Maintainers

- [OTimileyin](https://github.com/OTimileyin)
- [Pafekzy](https://github.com/Pafekzy)

Status: in development on Stellar testnet. Not audited; do not use with real funds.
