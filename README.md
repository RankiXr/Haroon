# Tensact Lab — Decentralized Wallet

This repository contains the current AppDeploy source snapshot for the Tensact Lab React frontend and its backend API.

## Included
- React 19 + TypeScript + Vite frontend
- Responsive wallet introduction and initial Create Wallet screen
- Backend API endpoints:
  - `GET /api/health`
  - `GET /api/networks`
  - `GET /api/tensaract`
- Tensaract node topology is illustrative data, not a live peer-to-peer network.

## Important implementation status
This is an early integrated frontend/API foundation, **not a production-ready cryptocurrency wallet**.
- Real wallet generation, import, encrypted key storage and recovery verification are not implemented.
- Real blockchain RPC connectivity, wallet signing, transaction broadcast, swaps and cross-chain bridges are not implemented.
- The current API returns network roadmap metadata and illustrative node data.
- The backend uses the AppDeploy SDK (`@appdeploy/sdk`) and the frontend uses the AppDeploy client (`@appdeploy/client`). Those platform integrations are available in the hosted AppDeploy environment; this source snapshot is not yet configured as a standalone local backend deployment.

## Security
Never commit `.env` files, API secrets, private keys, seed phrases or wallet backups. Private keys and recovery phrases must remain client-side and must never be sent to the backend.

## Hosted application
https://dectraze-wallet-xr-new-fhzift.v2.appdeploy.ai/

## Next engineering milestones
1. Configure a portable local backend or document AppDeploy runtime dependencies.
2. Add automated build, typecheck and API integration tests.
3. Implement secure client-side wallet generation and encryption using audited libraries.
4. Add chain-specific wallet connection and signing flows.
5. Complete security review before enabling real-money transactions.
