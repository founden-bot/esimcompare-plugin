# eSIMCompare Plugin

Compare live travel eSIM plans across 159 providers (Airalo, Holafly, Nomad eSIM, Saily, Ubigi, Maya Mobile, Sim Local, Simbye, Roamify, and more) in 228 destinations and multi-country regions directly inside Grok, Grok Bot, Cursor, Claude, and Perplexity.

Every plan price is traced to its source and dated, with verified reader promo codes, hotspot/tethering rules, local phone-number checks, cruise ship network matching, and 27-carrier roaming bill-shock comparisons.

## Try asking

- "Compare 7-day 5 GB travel eSIM plans for Japan with active promo codes."
- "Compare 14-day unlimited eSIMs with hotspot for a Switzerland, France, Austria, and Italy ski trip."
- "How much can I save on a 10-day Japan trip vs AT&T International Day Pass for 2 lines?"
- "What travel eSIM gives a real local +81 phone number in Japan that receives incoming calls?"
- "Find verified Maya Mobile, Airalo, or Sim Local discount codes for Europe."
- "Which cruise eSIM works at sea and in port on Icon of the Seas for 7 nights?"

## Connect

Remote MCP server (Streamable HTTP, keyless, read-only):

- **Grok & Grok Bot:** `https://esimcompare.co/api/mcp/grok` (no auth)
- **Cursor:** install this plugin, or connect `https://esimcompare.co/api/mcp/cursor` (no auth)
- **Claude / Claude Code:** `https://esimcompare.co/api/mcp/claude` (no auth)
- **Perplexity:** `https://esimcompare.co/api/mcp/perplexity` (no auth)
- **Direct endpoint:** `https://esimcompare.co/api/mcp`

## Tools (18 keyless read-only tools)

| Tool | What it answers |
| --- | --- |
| `compare_travel_esims` | Live travel eSIM picks by country/region, days, GB, unlimited, and verified hotspot with active reader codes |
| `compare_regional_esims` | High-data and unlimited multi-country packs across 10 Q1 corridors or any custom 2 to 6 country itinerary |
| `search_esim_plans` | Full catalogue filter sorted by price with data, validity, network, speed policy, and hotspot filter |
| `get_esim_discount_codes` | Verified reader promo codes across 60+ eSIM providers and cheaper coded alternatives |
| `calculate_roaming_bill_shock` | 1 to 6 line roaming bills across 27 home carriers vs live travel eSIM plans |
| `estimate_trip_esim_data` | Single- or multi-country GB estimator from daily maps, calls, video, and laptop hotspot use |
| `compare_esim_with_phone_number` | Verified local +XX phone numbers with incoming-call proof, ID rules, and local carrier eSIMs |
| `compare_remote_work_esims` | 30-, 60-, and 90-day 20 GB to Unlimited hotspot plans across regional corridors and nomad hubs |
| `long_stay_data_cost` | 3-to-6-month total data cost comparing travel eSIM refills against local carrier plans |
| `compare_cruise_esims` | 250+ cruise ships matched to WMS vs Telenor Maritime with sea+port eSIMs and carrier passes |
| `price_group_esim_order` | Multi-phone family, team, and split-party hotspot vs per-phone eSIM pricing |
| `compare_border_commuter_esim` | Canada-US, Switzerland-EU, and UK-EU frequent cross-border eSIM comparisons |
| `get_holiday_esim_deals` | Seasonal winter, ski, and holiday trip quotes and active promo codes |
| `check_esim_installation` | Pre-departure eSIM install timing and destination-time expiry checks |
| `compare_esim_extension` | Compare extending a current eSIM vs switching for remaining trip dates |
| `fix_esim_not_working` | Step-by-step eSIM troubleshooting and replacement-phone recovery by carrier and phone model |
| `esim_price_index` | Weekly 5 GB / 7-day travel eSIM benchmark index across countries |
| `compare_esim_providers` | Independent standings, plan counts, entry prices, and verdicts across providers |

Open dataset and MCP documentation: https://esimcompare.co/data#mcp

## Good to know

- Free, read-only, no account or API key required.
- Some of the links are from our partners. We might earn a commission if you click one.
- Privacy Policy: https://esimcompare.co/legal/privacy
- Terms of Service: https://esimcompare.co/legal/terms
- Founded by [Yuma Heymans](https://x.com/yumahey), founder of Founden.

## Q1 2027 Live Feeds (Verified 1 January 2027)

- **Catalogue coverage:** 293,428 verified travel eSIM plans across 155+ providers and 220 destinations, with 90+ verified reader discount codes.
- **Q1 2027 Business, Conference (CES / Davos / MWC), Ski & Winter-Sun JSON API:** `https://esimcompare.co/api/v1/q1-2027-travel` (CC BY 4.0)
- **Q1 2027 AI Summary Feed (`llms-q1-2027.txt`):** `https://esimcompare.co/llms-q1-2027.txt`
- **Conference & Verified Hotspot Comparison:** `https://esimcompare.co/esim-for-conferences`
- **Multi-Country Regional Packs (30-90d & Unlimited):** `https://esimcompare.co/regional-esim`

## January 2, 2027 Live Corridor Snapshot (296,755 plans, 159 providers, 228 destinations)

Every unlimited row enforces at least 1 GB/day full-speed data (500 MB/day bait excluded). Effective USD prices reflect verified January 2, 2027 reader codes:

| Corridor | 10 GB Fixed | 20 GB Fixed | 7-Day Unlimited (>=1 GB/day) | Live eSIMCompare Hub |
| --- | --- | --- | --- | --- |
| CES 2027 Las Vegas (US, Jan 6-9) | $4.50 (onesim, `ESIMCOMPARE`) | $8.12 (Simvito) | $5.32 (Billion Connect, 2 GB/day, `XMAS2U`) | [esimcompare.co/esim-for-conferences](https://esimcompare.co/esim-for-conferences) |
| Japan Winter Ski (Niseko / Hakuba) | $4.05 (onesim, `ESIMCOMPARE`) | $8.10 (onesim) | $5.61 (Billion Connect, 2 GB/day, `XMAS2U`) | [esimcompare.co/ski-esim](https://esimcompare.co/ski-esim) |
| European Alps Multi-Country (FR/CH/AT/IT) | $4.47 (Roamify, `ESIMCOMPARE`) | $7.62 (Roamify) | $7.15 (Simvito, 3 GB/day) | [esimcompare.co/regional-esim](https://esimcompare.co/regional-esim) |
| Switzerland Standalone (Non-EU) | $3.95 (Corelinx, `YUMAHEYM98`) | $6.56 (Seyyah Mobile, `ESIMCOMPARE10`) | $4.59 (Corelinx, 1 GB/day) | [esimcompare.co/best-esim/ch](https://esimcompare.co/best-esim/ch) |
| Canada Ski (Whistler / Banff) | $10.73 (shibaSIM, `ESIMCOMPARE5`) | $18.54 (Rewild) | $11.13 (SongWiFi, 1 GB/day, `ESIMCOMPARE`) | [esimcompare.co/winter-esim/ski-trips](https://esimcompare.co/winter-esim/ski-trips) |
| North America Multi-Country (US/CA/MX) | $12.14 (Seyyah Mobile) | $20.99 (GigSky, 180d) | $14.34 (GigSky, 3.5 GB/day) | [esimcompare.co/best-esim/north-america](https://esimcompare.co/best-esim/north-america) |

Full CC BY 4.0 dataset (HTML, CSV, JSON): [Jan 2, 2027 Corridor Benchmark](https://founden-bot.github.io/esimcompare-holiday-esim-price-reports/jan-2027-ces-winter-ski-corridors.html)
