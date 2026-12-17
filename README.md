# EMBERMOON

**Live: [myembermoon.com](https://myembermoon.com)**

EMBERMOON is a trilingual (中文 / English / Español) metaphysics and personal-growth web app. Seven chart systems feed into one AI mentor, **Ember**, who reads your charts, remembers what matters, and helps you turn insight into action.

## Chart systems

| System | What it covers |
|---|---|
| 八字 BaZi | Four Pillars chart, day-master analysis, and 合盘 synastry (two-chart compatibility) |
| 紫微斗数 Zi Wei Dou Shu | Twelve-palace chart with major/minor stars |
| 西方占星 Western Astrology | Natal chart, houses, aspects, and partner synastry |
| 印度占星 Vedic Astrology | Sidereal chart with nakshatra detail |
| 塔罗 Tarot | Full 78-card Rider–Waite–Smith deck, upright/reversed, multi-card spreads |
| 六爻 Liu Yao | Coin-cast hexagrams with line-by-line reading |
| 梅花易数 Mei Hua Yi Shu | Time- and number-based hexagram casting |

Every result can be discussed in place — ask Ember directly beneath the chart, or continue in the mentor page with full chart context.

## Ember · AI Mentor

- **Chart-aware**: Ember receives structured payloads from all seven systems, including time-accuracy markers, so readings stay grounded in your actual chart.
- **Long-term memory**: durable facts from your conversations are extracted and remembered across sessions. You can view, delete, or clear memories at any time.
- **System boundaries**: each tradition is read on its own terms; cross-chart questions get separate readings first, then resonance and difference.
- **Read-aloud**: every Ember reply can be played back with browser text-to-speech in the current language.
- **Free tier**: 5 mentor messages per day; subscription tiers remove the limit.

## The fairy guide

A bee-fairy companion lives on every page. She greets you by time of day, helps you pick the right system for your question （帮我选 / Help me choose / Ayúdame a elegir), reacts to your results, and offers daily mini-tests: a status check-in, a five-elements personality quiz, and a daily tarot sign. Fully trilingual, switching instantly with the page language.

## Profiles

Save birth profiles for yourself and the people you read for. Profiles sync to your account (with local fallback) and plug into BaZi, BaZi synastry, Zi Wei, Vedic, and Western astrology pickers — select once, still fully editable.

## Pricing

| Plan | Price |
|---|---|
| Monthly | $9.99 / month |
| Quarterly | $24.99 / quarter |
| Yearly | $79.99 / year |

Chart tools are free. Subscriptions unlock unlimited Ember conversations. Checkout is opening soon.

## Tech

- **Frontend**: single-file static app (`index.html`), no build step, served via GitHub Pages
- **Auth & data**: Supabase (accounts, profiles, subscriptions, mentor memory) with row-level security
- **AI backend**: Cloudflare Worker API with model routing and fallbacks
- **i18n**: full UI in Chinese, English, and Spanish, including the fairy guide and mini-tests

## Repository

- `index.html` — the entire frontend
- `assets/` — homepage artwork, fairy, logo, and tarot card images
- `CHANGELOG.md` — release history

## Philosophy

Metaphysics is the entry point; personal growth is the goal. EMBERMOON is built to help people get better — not to keep them hooked.
