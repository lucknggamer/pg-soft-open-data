# PG Soft game specifications and demo test records

This snapshot comes from [PGDemoHub](https://pgdemohub.app/), an independent guide to PG Soft demo games. PGDemoHub is not the game studio. The studio's own website is [pgsoft.com](https://www.pgsoft.com/). The guide contains affiliate links; the dataset does not.

The data covers 174 PG Soft games released between November 2017 and December 2026. It records the published return to player (RTP), hit rate, volatility and maximum win, with source links for every game. For 148 games it also has the result of our own 100-play demo session. The snapshot date is 26 December 2026.

## Files

- [CSV](pg-soft-catalog.csv) has one row per game, in UTF-8 with a byte order mark.
- [JSON](pg-soft-catalog.json) has the same fields. Missing values are null in the JSON and empty in the CSV.

Join editions on `game_id`. [datapackage.json](datapackage.json) lists the type of every field.

## Published specifications

| Field | Meaning |
| --- | --- |
| `rtp_percent` | Published RTP in percent, so 96.75 means 96.75% |
| `other_json_rtp_percent` | A different RTP found in the studio's product data. Filled for 20 games, null when we found no difference |
| `hit_rate_percent` | Published share of plays that pay something |
| `volatility` | `Low`, `Medium` or `High`. Null for three games |
| `max_win_multiple` | Published maximum win as a multiple of the bet |
| `release_date` | Release date in the studio's catalog |
| `source_pdf`, `source_json` | The studio documents the figures come from |

## Demo checks

| Field | Meaning |
| --- | --- |
| `feature_buy` | `documented`: in the game rules. `shown_in_demo` or `not_shown_in_demo`: checked in the demo on `demo_check`. `unverified`: not confirmed. `not_applicable`: the game has rounds instead of spins |
| `demo_spins` | `completed` (148 games), `not_completed` (25 games whose demo opened but did not settle spins) or `not_tested` (Candy Superwin, whose demo showed a maintenance message) |
| `unit`, `plays`, `credits_per_play` | What one play is, how many we made and the demo credits staked on each |
| `starting_credits`, `ending_credits`, `net_credits` | Demo balance before and after the session, and the difference |

One session of 100 plays says very little about RTP. Use the session records to see what we did, not to estimate a return or predict a result. Demo credits have no cash value.

## Some figures to check your import

- The mean of `rtp_percent` is 96.63.
- The lowest value is 94.14 (Win Win Won). The highest is 97.44 (Ninja vs Samurai and Flirting Scholar).
- 145 games fall between 96.50 and 97.00.

Every game has equal weight in the mean. An operator may run a different version of a game, so check the rules shown in the game you open.

## More

- [RTP analysis](https://pgdemohub.app/research/pg-soft-rtp-analysis/)
- [Demo test records](https://pgdemohub.app/research/pg-soft-demo-tests/)
- [How we check the data](https://pgdemohub.app/methodology/)
- [Corrections](https://pgdemohub.app/corrections/) and [contact](https://pgdemohub.app/contact/)

## Attribution

PGDemoHub (2026). *PG Soft game specifications and demo test records*. https://pgdemohub.app/research/pg-soft-rtp-analysis/

The compilation and our test records are published under [CC BY 4.0](LICENSE). Credit PGDemoHub, link to the license and say what you changed. Game names, trademarks and the linked documents belong to their owners. No game software or artwork is included. 18+
