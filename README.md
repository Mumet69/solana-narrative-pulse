# Solana Narrative Pulse

Analytics dashboard for Solana research/media teams: live CoinGecko category
rotation, trending attention, Solana-ecosystem breadth + gainers/losers, a
24h-change distribution chart, and an auto-generated weekly market note
(copy as Markdown).

Static single page, no build step. Open `index.html` or serve the folder.

## CoinGecko endpoints
- `GET /coins/categories?order=market_cap_change_24h_desc` — narrative rotation
- `GET /coins/markets?category=solana-ecosystem&price_change_percentage=24h,7d` — breadth, gainers/losers
- `GET /search/trending` — attention
- `GET /global` — macro context

Works without a key (public rate limits); optional free demo key
(`x-cg-demo-api-key`) stored only in browser localStorage.
Illiquid/micro categories and stablecoins are filtered so rotation/breadth
reflect tradable narratives; failures degrade honestly with notes.
Not financial advice.
