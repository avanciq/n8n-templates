# n8n templates - Avanciq + AIKIT

Importable n8n workflows (manual trigger -> HTTP Request -> sticky note with plain setup notes). Each HTTP node calls a live free endpoint; no secrets in the JSON. Import: n8n -> Workflows -> Import from file.

| File | What it does | Endpoint |
|---|---|---|
| `aikit_order_check.json` | pre-check one planned order against the venue's rules (tick, lot, min size, error code, nearest passing values) | api.tradingcheckup.com (AIKIT, keyless) |
| `aikit_explain_error.json` | explain an MT5 / Binance / Bybit / OKX error code with fix steps | api.tradingcheckup.com (AIKIT, keyless) |
| `ea_code_check.json` | rule check of trading-bot code (Python / Pine / MQL5) | api.tradingcheckup.com (AIKIT) |
| `a11y_check.json` | free automated WCAG check of one public page | api.avanciq.com (connector, keyless) |
| `model_retirement_watch.json` | watch AI model retirement dates | api.avanciq.com |

Free tiers: AIKIT 10 calls a day per conversation without a key (trial key: 200 credits or 14 days, `POST https://api.tradingcheckup.com/v1/aikit/trial`); Avanciq connector 20 calls a day per address. Prepaid credits and plans: https://tradingcheckup.com/pricing/?ref=sm.gh.n8n and https://avanciq.com/pricing/?ref=sm.gh.n8n . Facts and checks only, not financial, tax or legal advice.

MIT licence.

---
Original pack notes:

# n8n workflow templates - P0
5 importable workflow JSONs (manual trigger -> HTTP Request -> sticky note with plain instructions): aikit_explain_error, aikit_order_check, ea_code_check, a11y_check, model_retirement_watch.
TEST 9 Dec: each HTTP node's exact request replayed against the live free endpoints: 5/5 HTTP 200 (examples/out/n8n_replay.txt). NOT imported into n8n itself
(n8n needs Node >= 20; server has Node 18) -> import test = founder/next job on a machine with n8n.
n8n template rules (research 9 Dec, docs.n8n.io + creators.n8n.io): sticky notes explaining setup, no secrets in the JSON, review by n8n. Free. Founder needs an n8n creator account.
Note: the Switch Report has no API; its template only watches public retirement dates and links to the order page.
