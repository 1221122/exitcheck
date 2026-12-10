# EXIT CHECK

Before you buy a Solana long-tail token: can you actually sell it, and what will it cost you?

Built for the CoinGecko x Superteam "Long Tail" hackathon (Trading & Financial Markets track).

## What it does
- **Scanner**: pulls trending, new and top Solana DEX pools from the CoinGecko on-chain API, scores each 0-100 for exit-ability, and ranks them (Exitable / Caution / Trap).
- **Exit report**: for any token, shows what you would actually receive when selling $100 / $500 / $2,000 / $10,000 (or your own size) from pool liquidity.
- **Check a token**: paste a mint address, pool address or name.
- **On-chain permissions** read directly from Solana RPC: mint authority, freeze authority, Token-2022 permanent delegate, transfer fee, transfer hook.
- **Liquidity drain watch**: tracks liquidity over your session and flags pools that are draining.

## Score inputs
Price impact of a $500 sell, total liquidity, creator powers, pool age, volume/liquidity ratio, FDV/liquidity ratio, sell pressure, unique traders, liquidity drain.
Price impact uses a constant-product estimate; concentrated-liquidity pools can differ (the app says so).

## Run
Open `index.html` in a browser, or host it on GitHub Pages. No build step, no backend, no dependencies.

## API key
No key is stored in the code. By default the app uses CoinGecko's public on-chain endpoints. Optionally paste a CoinGecko API key in Settings; it is kept only in your browser's localStorage and sent only to CoinGecko.

Data by CoinGecko API. Not financial advice.
