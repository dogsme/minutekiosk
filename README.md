# MinuteKiosk

Pay per minute access for shared services, settled over Fiber Network payment channels on CKB testnet.

Small kiosks rent WiFi, printers, game consoles and desks in short bursts. Card fees eat a five minute sale and cash needs a till. MinuteKiosk gives the merchant a meter: set a price per minute, show a Fiber invoice, and the session clock extends only when the invoice settles. Customers can top up one minute at a time because channel payments are instant and cost a fraction of a cent.

## What is real, what is not
- Real: two Fiber testnet nodes (fnn v0.10.1), faucet funded CKB testnet wallets, a payment channel between them, invoice creation and payment through Fiber RPC, live CKB testnet tip on the landing page.
- Not real: no mainnet money, no hosted merchant node. The hosted page talks to a Fiber node RPC that the merchant runs locally, because a spending RPC must never be public. If no node is reachable, the app credits nothing and says so.

## Run it
1. Download fnn v0.10.1 from nervosnetwork/fiber releases, use config/testnet/config.yml.
2. Put a testnet private key in ckb/key (mode 600), set FIBER_SECRET_KEY_PASSWORD, start ./fnn -d nodeA.
3. Fund the node address from https://faucet.nervos.org (10,000 test CKB per claim).
4. Connect a peer and open a channel (minimum public relay funding 500 CKB).
5. Open index.html, set the merchant RPC to http://127.0.0.1:8227, create an invoice, pay it from the second node with fnn-cli payment send_payment.

## Audience and market
Internet cafes, print shops, game rental stalls and coworking desks in Southeast Asia already sell time in small slices. They need collection without cash handling or card minimums. MinuteKiosk starts with one seat and one meter, then grows to a multi seat dashboard with daily settlement reports.

## Roadmap
Now: merchant meter, real invoices, session clock. Next: QR display, multi seat dashboard, settlement report. Later: stablecoin pricing in local currency, hosted LSP onboarding, mainnet pilot with three shops.

Built by Icharu for the Fiber Network Product Hackathon. Testnet only.
