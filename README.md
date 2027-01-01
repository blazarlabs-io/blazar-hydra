# blazar-hydra

Backend for the **Blazar** payment protocol. Users deposit funds on Cardano L1, pay merchants
**off-chain inside a Hydra head (L2)** — fast and feeless — and settle back to L1 at any time.

Runs on **Hydra 2.x** (`hydra-node 2.2.0`) against Cardano **Protocol Version 11 (PV11)**,
backed by a local **`cardano-node 11.0.1`**.

> **New here?** Read [`doc/hydra-2x-migration.md`](./doc/hydra-2x-migration.md) for the
> architecture, the Hydra 2.x funding model, and the (critical) protocol-parameter setup.

## Status (12 October 2026)

Since [pull request #92](https://github.com/blazarlabs-io/blazar-hydra/pull/92):

- **The payer signs every payment.** The payer's phone registers its ed25519 public key
  (`PUT /accounts/me/public-key`) and deposits are locked under that key. The validator's `Pay`
  requires the payer's signature over the `PayInfo` being paid
  ([`lib/consent.ak`](./src/onchain/hydra-pay/lib/consent.ak)), and the backend refuses an
  authorization without it.
- **A head closes and fans out, also after withdrawals.** A commit deposits only the user's funds
  UTxO, validation tokens minted on L1 are no longer burned inside the head, and `Close` is sent
  only when the head output on L1 and the L2 state hold the same tokens. See
  [Fanout after decommit](./doc/hydra-2x-migration.md#fanout-after-decommit-resolved-in-october-2026).

Verified on Cardano preprod on 12 October 2026: five heads were opened, used, closed and finalized,
with `hydra-node 2.4.1` (build `44173ead` of the Hydra `master` branch), `cardano-node 11.1.2`, and
Kupo + Ogmios as the L1 provider (`PROVIDER_TYPE=kupmios`). [`docker-compose.yaml`](./docker-compose.yaml)
still pins `hydra-node 2.2.0` and `cardano-node 11.0.1`; that stack has not been re-run with this code.

## How it works

```
              deposit (L1)            open-head + fund (L1→L2)         pay (L2, off-chain)         withdraw / close (L2→L1)
  user ──────────────────────▶ Blazar validator ──────────▶ Hydra head ──────────────▶ merchant ──────────────▶ L1
```

- **Deposit** — users lock funds at the Blazar validator on L1 (one UTxO per user, by datum).
- **Open head & fund** — the admin opens an empty Hydra head (`Init`) and adds the deposits
  as **incremental commits**, plus a pure-ADA admin collateral UTxO. The head becomes `RUNNING`.
- **Pay** — users pay merchants with feeless, instant transactions **inside the head**. Each
  payment is signed by the payer's phone, and the validator verifies the signature.
- **Settle** — users and merchants withdraw to L1 via **decommit** at any time; closing the
  head fans every remaining UTxO out to L1.

The on-chain validator (Aiken, PlutusV3) enforces the rules; this server builds the
transactions and drives the head.

## Architecture

```
┌──────────────┐  socket   ┌──────────────┐  ws/http  ┌──────────────┐  https  ┌───────┐
│ cardano-node  │◀─────────▶│ hydra-node-1 │◀─────────▶│ blazar-hydra  │◀───────▶│ caddy │
│   11.0.1      │node.socket│    2.2.0     │  :4001    │  (this API)   │         │ (TLS) │
└──────────────┘           └──────────────┘           └──────────────┘         └───────┘
        ▲                                                     │
        └───────────────────── L1 (preprod) ◀── L1 provider (Lucid) ─┘
```

The hydra-node follows L1 through the **local cardano-node socket** (`--node-socket`), **not**
hydra-node Blockfrost mode — on the free Blockfrost tier the node drifts and rejects
operations as `unsynced`. This server reaches L1 through its Lucid provider: Blockfrost in this
compose stack, Kupo and Ogmios in the deployment verified in October 2026 (`PROVIDER_TYPE=kupmios`).
See the [migration doc](./doc/hydra-2x-migration.md#do-not-use-hydra-node-blockfrost-mode).

## Documentation

| Doc | Contents |
|---|---|
| [`doc/hydra-2x-migration.md`](./doc/hydra-2x-migration.md) | Architecture, 2.x funding model, **cost-model / protocol-parameter setup**, node config, runbook, troubleshooting |
| [`doc/api-integration.md`](./doc/api-integration.md) | Full API reference (request/response schemas, integration notes) |
| [`doc/requirements_and_design.md`](./doc/requirements_and_design.md) | Problem, design, use cases, on-chain validator details |
| [`doc/INCREMENTAL_FEATURES_COMPLETE_GUIDE.md`](./doc/INCREMENTAL_FEATURES_COMPLETE_GUIDE.md) | Incremental commit / decommit walkthrough |
| [`doc/m3-payments-and-btc.md`](./doc/m3-payments-and-btc.md) | M3: payment contract, BTC testnet deposits, configuration, run/test, seeding, results on preprod |

## Repository layout

```
src/
  api/                 Express app, routes, request/response schemas
  offchain/
    handlers/          One handler per endpoint (deposit, open-head, pay-merchant, …)
    tx-builders/       Transaction builders (deposit, commit-funds, pay, withdraw, merge)
    lib/               HydraHandler (WS/HTTP client), types, transaction helpers
  onchain/hydra-pay/   Aiken validator (PlutusV3) and its types/checks
  prisma/              SQLite schema + DB ops (head/process state)
doc/                   Documentation (see table above)
docker-compose.yaml    Deployment stack (cardano-node + hydra-node + this API + caddy)
Dockerfile             Build for the blazar-hydra image
```

## Run with Docker

[`docker-compose.yaml`](./docker-compose.yaml) brings up the full stack (cardano-node,
hydra-node, this API, caddy). [`protocol-parameters.json`](./protocol-parameters.json) (the
L2 ledger params) is included — but its **cost models must be regenerated to match the current
network** (see [below](#protocol-parameters--cost-models-important)) or script transactions
fail. You must also provide these **deployment-specific files** alongside the compose
(not committed):

- `.env` — see [Configuration](#configuration)
- `credentials/` — the hydra/cardano signing keys
- `Caddyfile` — reverse-proxy config

```bash
docker compose pull blazar-hydra        # or build locally: docker compose build
docker compose up -d
# wait for cardano-node to sync, then the API is reachable through caddy
docker exec cardano-node cardano-cli query tip --testnet-magic 1 --socket-path /ipc/node.socket
```

See the [operational runbook](./doc/hydra-2x-migration.md#operational-runbook) for the full
deploy/redeploy procedure.

## Local development

```bash
cd src
npm install
cp .env.template .env    # then fill it in (see Configuration)
npm run dev              # tsx watch ./api/index.ts
```

Other scripts (run from `src/`):

| Command | Description |
|---|---|
| `npm run build` | Type-check / compile (`tsc`) |
| `npm test` | Run the test suite (`vitest`) |
| `npm run lint` | Lint (`eslint`) — `npm run lint:fix` to autofix |
| `npm run format` | Format with Prettier |
| `npm run deploy` | Deploy the Blazar validator (sets `VALIDATOR_REF`) |
| `npm run demo` | End-to-end demo script |

## Configuration

Environment variables (`src/.env.template`):

| Variable | Description |
|---|---|
| `PORT` | Port this API listens on |
| `PROVIDER_TYPE` | L1 provider used by Lucid: `kupmios` (Kupo + Ogmios) or `blockfrost` (default) |
| `KUPO_URL`, `OGMIOS_URL` | Kupo and Ogmios URLs; required with `PROVIDER_TYPE=kupmios` |
| `PROVIDER_PROJECT_ID`, `PROVIDER_URL` | Blockfrost project id and API URL; required with `PROVIDER_TYPE=blockfrost` |
| `NETWORK` | `Mainnet` \| `Preprod` |
| `VALIDATOR_REF` | Tx hash that deployed the Blazar validator (its reference script) |
| `SEED` | 24-word mnemonic of the **Admin** wallet (signs head-management transactions) |
| `HYDRA_KEY` | Script hash of the Hydra Initial validator (a parameter of the Blazar validator) |
| `ADMIN_NODE_WS_URL` | hydra-node WebSocket URL (e.g. `ws://hydra-node-1:4001`) |
| `ADMIN_NODE_API_URL` | hydra-node HTTP API URL (e.g. `http://hydra-node-1:4001`) |
| `LOGGER_LEVEL` | `debug` \| `info` |
| `DATABASE_URL` | SQLite URL (can point to a local file) |

> The demo scripts require additional optional variables that are not needed to run the server.

### Protocol parameters / cost models (important)

The hydra-node validates L2 transactions against `protocol-parameters.json`. Its **cost models
must match the current network (preprod PV11)**, or every script transaction is rejected with
`ScriptIntegrityHashMismatch`. They are baked into a head at `Init`, so regenerate them and
open a **fresh** head when the network's cost models change — see
[the migration doc](./doc/hydra-2x-migration.md#l2-protocol-parameters-cost-models--critical).

## API endpoints

Full schemas and integration notes in [`doc/api-integration.md`](./doc/api-integration.md).

| Method & path | Purpose |
|---|---|
| `POST /deposit` | Lock user funds at the Blazar validator on L1 |
| `POST /open-head` | Open an (empty) head and fund it from deposits; returns `{operationId}` |
| `GET /state?id=` | Head/funding status (`INITIALIZING → MERGING → COMMITTING → RUNNING`, …) |
| `GET /query-funds?address=` | A user's/merchant's funds on L1 and L2 |
| `POST /pay-merchant` | Pay a merchant off-chain inside the head (L2) |
| `PUT /accounts/me/public-key` | Register the payer phone's ed25519 public key (once per account) |
| `GET /payments/:id/sign-payload` | The funds UTxO a payment would spend and the `PayInfo` bytes to sign |
| `POST /payments/:id/authorize` | The payer's consent; requires the phone's signature over `PayInfo` |
| `POST /incremental-commit` | Add funds to a running head |
| `POST /withdraw` | Settle funds L2→L1 via decommit |
| `POST /withdraw/l1` | Pay out a user's funds that sit at the validator on L1 (after a decommit or a fanout) |
| `POST /incremental-decommit` | Decommit a single funds UTxO L2→L1 |
| `POST /close-head?id=` | Decommit merchant funds, `Close`, `Fanout`, then pay the users out on L1 |

> **Closing a head.** Until October 2026 a head that had an incremental decommit could not reach
> `Fanout`. The causes were in this application and are fixed (pull request #92); see
> [doc/hydra-2x-migration.md](doc/hydra-2x-migration.md#fanout-after-decommit-resolved-in-october-2026).

## Tech stack

- **Off-chain / backend:** TypeScript, [Lucid Evolution](https://github.com/Anastasia-Labs/lucid-evolution),
  Express, `ws`, Axios, Prisma + SQLite, Zod; tested with Vitest.
- **On-chain:** Aiken (PlutusV3) validator.
- **Infra:** cardano-node `11.0.1`, hydra-node `2.2.0`, Caddy (as pinned in `docker-compose.yaml`; see
  [Status](#status-12-october-2026) for the versions of the October 2026 runs).

## License

The project's original source code is licensed under the [Apache License 2.0](LICENSE), consistent with the Project Catalyst 1200128 open-source commitment. See [NOTICE](NOTICE) for attribution and scope. Third-party dependencies, bundled third-party assets and files with separate licence notices retain their respective licences.
