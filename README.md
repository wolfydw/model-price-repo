# model-price-repo

Cloud pricing catalog for ydw.cool. One existing GitHub Actions workflow continues to synchronize overseas model prices every ten minutes. Domestic prices are maintained only from tables explicitly supplied by the owner as of 2026-10-24.

## Domestic manual pricing

The single source is [manual-prices.json](manual-prices.json). Enter prices per million tokens in the existing USD ledger convention, without exchange conversion. The owner supplies all replacements; this repository does not fetch domestic official websites or accept domestic LiteLLM prices.

The publisher filters domestic upstream entries before merging and applies manual prices after every automatic alias, legacy override, field exclusion and cache completion. It removes stale manufacturer peak/context rules from explicitly supplied cards. Future domestic model prices are not automatically introduced. The source date, policy and exact owner model are attached to each generated card.

Unprovided existing domestic cards are frozen in the same file, marked frozen_pending_owner_manual. They retain their existing rates and rules until an owner supplied replacement is available. In particular, kimi-k3 and kimi-k3-1 remain separate exact names. To replace one, remove its covered targets from frozen_models and add the explicit owner card to models. Adding a price card does not change production model allowlists.

The 2026-10-24 owner table contains eleven exact model cards. Kimi K3.1 Pro cache write 13/26 is recorded as default/one-hour TTL. DeepSeek V4 Flash and V4.1 Flash have distinct owner prices, without automatic manufacturer peak multipliers.

On 2026-11-15 the owner approved a twelfth exact card, `deepseek-v4.1-flash-1017`, using the current `deepseek-flash` input / output / cache-write / cache-read prices of 2 / 8 / 1 / 0.04 USD per million tokens. Its bare and `deepseek/` keys use an independent numeric manual entry. Future changes to `deepseek-flash` do not update this snapshot; no automatic inheritance logic was added.

On 2026-12-04 the owner directed a manual sync of six exact Kimi cards from the tnt upstream model-plaza cards. The table records their raw per-token values normalized to USD per million tokens, before the `Kimi官key` group rate of 0.3. `kimi-k3` remains distinct from `kimi-k3-1`; the K2.7 Code cards have no specified one-hour cache-write fee, so that field remains absent. The owner subsequently directed doubling every specified numeric fee on the two exact highspeed cards to align with Qiaoran upstream. The Kimi cards are `kimi-k2.6` (6.5 / 27 / 0 / 1.3 / 0), `kimi-k2.7-code` (6.5 / 27 / 0 / 1.3 / —), `kimi-k2.7-code-highspeed` (13 / 54 / 0 / 2.6 / —), `kimi-k3` (20 / 100 / 2 / 2 / 2), `kimi-k3.1-pro` (13 / 68 / 13 / 1.3 / 26), and `kimi-k3.1-pro-highspeed` (26 / 136 / 26 / 2.6 / 52). Values are input / output / cache-write / cache-read / one-hour cache-write.

On 2026-12-07 the owner approved eight GLM exact-model cards using the highest explicit quote for each of the four fees across Kedaya, tntapi, sourcesdata, and Qiaoran. The values are base USD per million tokens before group multipliers. Each exact model is published under its bare and zai/ catalog keys. The approved glm-5.1 card replaces its former frozen context tiers.

On 2026-12-08 the owner applied the same highest-quote policy to the three MiniMax models listed by Kedaya. The fixed standard-tier base prices from Kedaya, tntapi, and sourcesdata are 2.1 / 8.4 / 0 / 0.42 for MiniMax-M3, 1 / 4 / 0 / 0.1 for MiniMax-M3.1-Flash, and 5 / 20 / 0 / 0.3 for MiniMax-M4. The values are input / output / cache-write / cache-read in USD per million tokens before group multipliers. Each card is published under its bare and `minimax/` catalog keys.

## Overseas automatic pricing

The existing native provider selection, complete-card updates, aliases and GPT pricing overrides remain in config.json. As of 2026-10-25, GPT-6.1 Sol again retains its native pricing tiers above 272K prompt tokens: input/cache rates are 2x and output rates are 1.5x their corresponding base tier, including Standard, Batch, Flex, Priority and Ultrafast. The domestic manual layer has final authority over domestic cards; overseas cards continue automatic synchronization. This change affects future billing after the existing production hot reload and does not recalculate historical charges.

## Publish and verify

On 2026-11-30, ydw.cool restored Gemini 4 Argon and Carbon to the Google Cloud
standard rates of 4 / 20 / 0.20 USD per million input / output / cache-read
tokens before group multipliers. The expired-promotion rule replaces matching
old rates in the standard, Priority, Batch and Flex tiers while LiteLLM catches
up. A later upstream value takes precedence when it differs from the old rate.
[Google Cloud pricing](https://cloud.google.com/model-garden/pricing#gemini-4)

GPT-6.2 input / output / cache-read prices prefer the native OpenAI cards:
Sol is 2 / 10 / 0.1 and Astra is 8 / 40 / 0.4 USD per million tokens,
without group multipliers. The initial relay quotes are no longer used.
Strictly above 272,000 input tokens, the whole request uses 2x input/cache
and 1.5x output prices. When a native text or cache-read tier is missing,
reviewed defaults use the current base rate without overriding published tiers.
Cache writes also use the native generation's prices, without inheriting fields
from GPT-6.1 Sol or GPT-6 Astra. Standard short / 12h writes are 2.5 / 5 for Sol
and 10 / 20 for Astra, in USD per million tokens. Sub2API applies the default
Ultra Fast promotional multiplier and its expiration at request time, retaining
explicit channel overrides. Domestic manual prices retain final authority.

Run the existing publisher:

    python3 scripts/sync_prices.py --config config.json --repo-root .

The production configuration rejects --official-config before making any network request. Archived official parsers and fixtures remain for offline historical regressions only. The workflow no longer restores official source caches or calls domestic websites.

The publisher emits model_prices_and_context_window.json and its SHA-256 in one commit. The deployment repository locks source commit and file hashes in patches/official-pricing-source.json. Regression execution on the production host uses scripts/ydw.sh check; the registered maintenance suite runs the publishing repository's offline tests, including test_manual_prices.py. Do not bypass the host resource lock with a direct test runner.

Before changing the published catalog, create a protected backup with the deployment maintenance entry point. After publishing, verify all supplied prices, no stale manufacturer time rules, unchanged model allowlists/multipliers, and the production in-memory default-pricing API after its normal hot reload. Rollback restores the preceding publication commit and matching deployment lock; it never recalculates historical balances.

## License

See [LICENSE](LICENSE). This repository is based on Wei-Shaw/model-price-repo and the native LiteLLM pricing catalog.
