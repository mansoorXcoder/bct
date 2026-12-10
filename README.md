# Blockchain Land Record Management System

A local prototype for managing land records, allocations, ownership transfers, leases, and supporting documents. The application uses SQLite for operational records and a Solidity registry on Ganache for on-chain state and document references.

## Architecture and technology

| Component | Role |
| --- | --- |
| Browser | HTML, CSS, and JavaScript provide role-based workflows. MetaMask signs login challenges and transactions. Leaflet, Leaflet Draw, and Turf support map display and geometry. |
| API | Node.js and Express expose identity, land, allocation, transfer, document, audit, and GIS endpoints. |
| Database | SQLite via `better-sqlite3` stores application records, including users, regions, and audit history. |
| Blockchain | Solidity contracts on Ganache record registry state. The backend and deployment scripts use ethers, and the compiler script uses solc. |
| Documents | PDFKit generates PDFs. The document workflow uses IPFS for file storage and can anchor SHA-256 hashes and IPFS CIDs on-chain. |

## Features

- Wallet-signature login and supervisor-managed registration for officer and citizen accounts.
- Land and ownership records with allocation, transfer, lease, and audit workflows.
- Document generation, retrieval, and verification against recorded references.
- GIS maps for Krishna and NTR, with district-boundary checks enabled when the matching reference geometry is imported.

## Local setup

Install Node.js 22 or later with npm, Git LFS, Ganache, and the MetaMask browser extension. Run the commands below from the repository root. For IPFS document operations, run a local IPFS daemon with its API on port 5001 and its HTTP gateway on port 8080.

```sh
git lfs install
git lfs pull
npm ci
```

On Windows, install Python and the Visual Studio Build Tools with the Desktop development with C++ workload so npm can build the native SQLite dependency.

Start your Ganache workspace. The application defaults to RPC `http://127.0.0.1:7546`, network ID `5778`, and chain ID `1337`. Connect MetaMask to that RPC with chain ID `1337` and use the wallet registered for the role you want to exercise.

See the [original Ganache workspace notes](DEVELOPMENT-NETWORK.txt) for the documented mining and hardfork settings.

| Setting | Default or purpose |
| --- | --- |
| `BLOCKCHAIN_RPC_URL` | `http://127.0.0.1:7546` |
| `NETWORK_ID` and `CHAIN_ID` | `5778` and `1337` for the application |
| `EXPECTED_NETWORK_ID` | Optional network check for contract deployment and record synchronization |
| `INITIAL_SUPERVISOR_WALLET` | Ganache account #0 for a new deployment. Set it in the shell before seeding if it is required explicitly. |
| `IPFS_API_URL` | `http://127.0.0.1:5001` |
| `AUTH_TOKEN_SECRET` | Optional signing secret. Otherwise the API generates a secret at startup. |
| `PORT` | API port `3000`. The browser client expects port 3000. |

The API and deployment scripts load a project-root `.env`. The seed script reads `INITIAL_SUPERVISOR_WALLET` from the shell or uses the deployer address in `deployment/output/LandRegistry.json`.

For an existing workspace, retain its SQLite database and matching deployment artifact. Follow [the patch instructions](INSTALL_PATCH.txt) if you need to migrate an existing registry to a new contract.

For a fresh Ganache workspace, set `INITIAL_SUPERVISOR_WALLET` to account #0, compile and deploy the contract, and initialize SQLite. The deployment command asks for `DEPLOY_NEW_CONTRACT` before writing the new contract address to the artifact.

```sh
npm run contract:compile
npm run contract:deploy
npm run seed
```

## Run and use

1. Run `npm start` and open `http://localhost:3000/api/health` to check the API.
2. Serve `frontend/` using VS Code Live Server with the included workspace settings, or use another static HTTP server with `frontend/` as its document root. Open the frontend on the same host as the API.
3. Connect MetaMask and sign the login challenge. Sign in as the supervisor to register officer and citizen wallets, then switch accounts to use their workflows.
4. Follow the [GIS setup guide](GIS-INSTALL.md) to import district and road/water reference layers. Run `npm run gis:verify-data` after import.

## Repository layout

| Path | Contents |
| --- | --- |
| `backend/` | Express entry point, routes, controllers, middleware, services, and blockchain configuration |
| `frontend/` | Browser application and styles |
| `contracts/` | Solidity registry sources |
| `database/` | SQLite connection, schema, migrations, and seed script |
| `deployment/` | Contract compilation, deployment, and synchronization tools and artifacts |
| `data/gis/` | GIS reference catalogue and source data |
| `documents/` | Bundled generated-document archive |
| `scripts/` | GIS acquisition, preparation, import, and verification |
| `doc/related/` | Research, dataset references, project reviews, and prior implementations |
| Root notes and tools | Network settings, patch notes, source inspections, maintenance scripts, and `system-test.js` |

See the [supporting materials index](doc/related/README.md) for the archived project and research materials.
