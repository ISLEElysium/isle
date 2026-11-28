# ISLE

The (3,3) reserve currency of Elysium.

In Greek myth, Elysium is the Isles of the Blessed. ISLE takes the OHM model (stake, bond, treasury) to Elysium mainnet: rebases land every five minutes, bonds are read from the chain before anything is credited, and the treasury is a single wallet anyone can check.

- Site: https://isleelysium.xyz
- App: https://isleelysium.xyz/app
- Docs: https://isleelysium.xyz/docs
- X: https://x.com/ISLEElysium
- $ISLE on Elysium: `0xa5312ad9fcd4a1e6933221703cd25d98d2cf200f`

## How it works

- **Stake.** ISLE becomes sISLE. The index steps up at every rebase, so the balance compounds without a claim.
- **Bond.** Pay HYPE, WHYPE or USDC to the treasury and receive ISLE below market, vesting over five days.
- **Treasury.** One wallet on Elysium. Its HYPE and USDC balances are read live.

A bond or a stake is a real transfer. The server reads the transaction receipt from Elysium, checks the sender and the amount that arrived, and credits it once. The same transaction is refused a second time.

## Run it

Node 18 or newer. No dependencies.

```sh
node server/index.js
```

| Variable | What it does |
| --- | --- |
| `PORT` | Port to listen on (default 8342) |
| `DATA_PATH` | Where the ledger file is kept. Put it on a persistent disk |
| `TREASURY_WALLET` | The treasury address. Bonds and stakes are refused until it is set |
| `ISLE_MINT` | The token address. Staking and bonds open when it is set |
| `ADMIN_KEY` | Enables the admin routes (pause, mint, boost, payouts) |
| `X_URL`, `GH_URL` | Links for the X and GitHub icons |
| `RPC_URL`, `CHAIN_ID`, `EXPLORER` | Elysium mainnet by default (99901) |

## License

MIT
