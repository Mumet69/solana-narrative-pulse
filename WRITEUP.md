# Submission write-up — Long Tail (Analytics / Data / Media)

**Product:** Solana Narrative Pulse
**One-liner:** An analytics agent that reads CoinGecko category rotation,
trending attention and Solana-ecosystem breadth live, then drafts a cited
weekly market note for Solana research/media teams.

## What I built
- Narrative rotation board: heating/cooling CoinGecko categories by 24h
  market-cap change (micro/illiquid categories filtered, bars + mcap).
- Solana ecosystem pulse: breadth (% green), regime label, median 24h/7d,
  tracked volume, Solana category mcap, global context, and a histogram of
  24h changes across the liquid token set (stablecoins excluded).
- Gainers/losers tables (24h + 7d, mcap, volume) and CoinGecko trending.
- Auto weekly note generator: headline, rotation, gainers/losers, attention,
  "what to watch next week" — every claim carries its live number; one-click
  Markdown copy for newsletters/threads.

## CoinGecko endpoints
`/coins/categories`, `/coins/markets?category=solana-ecosystem`,
`/search/trending`, `/global`. No key required; optional demo key raises limits.

## Solana integration / why Solana
The tracked universe is the CoinGecko Solana-ecosystem category, analysed as
a Solana-native tape (breadth/regime/dispersion) rather than generic crypto:
Solana narratives rotate fast (memes, DePIN, AI agents), and category +
breadth data turns that rotation into a publishable weekly note in seconds.

## Honest scope
Rule-based synthesis over live data, not ML and not financial advice.
Filters and thresholds are in source; endpoint failures are disclosed in
"Data notes" instead of being faked.
