# RSG Framework txAdmin recipe

> **For FiveM for GTA V Enhanced only** (`cfx-server`), not FiveM Legacy. Not yet tested on a live server.

Installs mapmanager, the latest oxmysql, rsg-ipl, rsg-voice, rsg-core, rsg-character, rsg-inventory, rsg-hud, rsg-phone, rsg-taxi, rsg-pizza, rsg-newspaper, rsg-forklift, rsg-armouredvan, rsg-medcourier, rsg-tow, rsg-salvage, rsg-garbage, rsg-medic, rsg-firefighter, rsg-mechanic, rsg-police, rsg-anpr, rsg-sirens, rsg-cctv, rsg-drone, rsg-droneshow, rsg-hunting, rsg-fishing, rsg-jobcentre, rsg-housing, rsg-realestate, rsg-doorlock, rsg-chat, rsg-nightclubs, rsg-stashhouse, rsg-storerobbery, rsg-streetdealer, rsg-drugs, rsg-outdoorweed, rsg-securityvan, rsg-cartheft, rsg-hotwire, rsg-vehicledamage, rsg-getaway, rsg-smuggling, rsg-races, rsg-carmeet, rsg-darts, rsg-golf, rsg-range, rsg-vending, rsg-storage, rsg-smoking, rsg-chopshop, rsg-weaponplant, rsg-importexport, rsg-gangs, rsg-puzzles, rsg-casinoheist, rsg-kortzheist, rsg-jewelheist, rsg-paletoheist, rsg-business, rsg-banking, rsg-economy, rsg-weather, rsg-admin, rsg-anticheat, rsg-dealership, rsg-garages, rsg-customs, rsg-carwash, rsg-weedshop, rsg-helitours, rsg-arcade, rsg-target, rsg-gizmo, rsg-fuel, rsg-casino, rsg-reputation, rsg-screenshot, rsg-cayoperico, all database tables (rsg_characters, rsg_core_settings, rsg_outfits, rsg_face_presets, rsg_stashes, rsg_items, rsg_phone_*, rsg_banking_*, rsg_economy_*, rsg_anticheat_log, rsg_dj_*, rsg_nightclub*, rsg_dealership_*, rsg_admin_bans, rsg_admin_logs, rsg_admin_locations, rsg_casino_state, rsg_casino_wheel, rsg_casino_wheel_cars, rsg_reputation, rsg_reputation_log, rsg_business, rsg_business_staff, rsg_business_log, rsg_garbage_*, rsg_streetdealer_sales, rsg_drugs_*, rsg_police_*, rsg_anpr_*, rsg_jobcentre_*, rsg_housing_*, rsg_storage_*, rsg_chat_mutes) and server.cfg.

## Voice
rsg-voice uses Enhanced's server-side voice API, so server.cfg only needs `voice_internal`.

## Install
Use a new, empty server data folder and database.

1. In txAdmin setup choose **Remote URL Template**.
2. Paste `https://raw.githubusercontent.com/Rexshack-FiveM/txAdminRecipe/main/recipe.yaml`
3. Enter your license key and database details, then run the recipe.
4. Save and start the server.

## Manual install
1. Put `mapmanager`, `oxmysql`, `rsg-ipl`, `rsg-voice`, `rsg-core`, `rsg-character`, `rsg-inventory`, `rsg-hud`, `rsg-phone`, `rsg-taxi`, `rsg-pizza`, `rsg-newspaper`, `rsg-forklift`, `rsg-armouredvan`, `rsg-medcourier`, `rsg-tow`, `rsg-salvage`, `rsg-garbage`, `rsg-medic`, `rsg-firefighter`, `rsg-mechanic`, `rsg-police`, `rsg-anpr`, `rsg-sirens`, `rsg-cctv`, `rsg-drone`, `rsg-droneshow`, `rsg-hunting`, `rsg-fishing`, `rsg-jobcentre`, `rsg-housing`, `rsg-realestate`, `rsg-doorlock`, `rsg-chat`, `rsg-nightclubs`, `rsg-stashhouse`, `rsg-storerobbery`, `rsg-streetdealer`, `rsg-drugs`, `rsg-outdoorweed`, `rsg-securityvan`, `rsg-cartheft`, `rsg-hotwire`, `rsg-vehicledamage`, `rsg-getaway`, `rsg-smuggling`, `rsg-races`, `rsg-carmeet`, `rsg-darts`, `rsg-golf`, `rsg-range`, `rsg-vending`, `rsg-storage`, `rsg-smoking`, `rsg-chopshop`, `rsg-weaponplant`, `rsg-importexport`, `rsg-gangs`, `rsg-puzzles`, `rsg-casinoheist`, `rsg-kortzheist`, `rsg-jewelheist`, `rsg-paletoheist`, `rsg-business`, `rsg-banking`, `rsg-economy`, `rsg-weather`, `rsg-admin`, `rsg-anticheat`, `rsg-dealership`, `rsg-garages`, `rsg-customs`, `rsg-carwash`, `rsg-weedshop`, `rsg-helitours`, `rsg-arcade`, `rsg-target`, `rsg-gizmo` and `rsg-fuel` in `resources`.
2. Import `rsg-core/sql/rsg-core.sql`, `rsg-character/sql/rsg-character.sql` and `rsg-inventory/sql/rsg-inventory.sql`, `rsg-phone/sql/rsg-phone.sql`, `rsg-banking/sql/rsg-banking.sql` and `rsg-admin/sql/rsg-admin.sql` (optional: the tables are also created automatically).
3. Copy `server.cfg`, replacing the `{{...}}` values and `RSG_DB_CONNECTION`.

See DOCS.md for what the recipe needs.

## 1.64.0: vending machines
Adds rsg-vending (after rsg-golf in server.cfg). It has no tables.

## 1.65.0: storage units
Adds rsg-storage (after rsg-vending in server.cfg) with the tables `rsg_storage_units` and `rsg_storage_refunds`.

## 1.66.0: smoking
Adds rsg-smoking (after rsg-storage in server.cfg). It has no tables.


## Support
- https://buymeacoffee.com/rexshack
- https://rexshack.tebex.store

## Discord logs
All RSG resources log through rsg-core. In `server.cfg`, remove the `#` from `set rsg_webhook` and add your Discord webhook URL (use `set`, never `setr`). One URL covers everything; add `set rsg_webhook_<channel>` lines (core, character, inventory, voice, phone, taxi, pizza, newspaper, forklift, armouredvan, medcourier, tow, salvage, garbage, medic, firefighter, mechanic, police, sirens, anpr, drone, hunting, fishing, dj, stashhouse, storerobbery, streetdealer, drugs, securityvan, cartheft, hotwire, getaway, smuggling, races, carmeet, darts, golf, range, vending, smoking, chopshop, weaponplant, importexport, gangs, garages, cctv, casinoheist, kortzheist, jewelheist, paletoheist, customs, carwash, business, banking, admin, weather) to split logs. Check with `/webhooktest`. See the rsg-core DOCS.md.

## rsg-hud 1.2.0
The recipe imports `rsg-hud/sql/rsg-hud.sql` (table `rsg_hud_settings`), and server.cfg sets `setr game_enableFlyThroughWindscreen true` for the seatbelt. Existing servers should add that line themselves.

## 1.47.0: car wash and dirty money
Adds rsg-carwash (after rsg-customs in server.cfg). Crimes pay dirty money from rsg-core 2.22.0 on; `Config.DirtyMoney.Enabled = false` there switches it off.

## 1.48.0: weed shop
Adds rsg-weedshop (after rsg-carwash in server.cfg).

## 1.49.0: helicopter tours
Adds rsg-helitours (after rsg-weedshop in server.cfg).

## 1.50.0: siren control
Adds rsg-sirens (after rsg-police in server.cfg).

## 1.51.0: armoured van and medicine courier jobs
Adds rsg-armouredvan and rsg-medcourier (after rsg-forklift in server.cfg).

## 1.52.0: weapon smuggling
Adds rsg-smuggling (after rsg-gangs in server.cfg) and its table.

## 1.53.0: hacking puzzles
Adds rsg-puzzles (before rsg-casinoheist in server.cfg). The heists use it.

## 1.54.0: races
Adds rsg-races (after rsg-smuggling in server.cfg) and its table.

## 1.55.0: number plate recognition
Adds rsg-anpr (after rsg-police in server.cfg) and its tables.

## 1.56.0: car meet
Adds rsg-carmeet (after rsg-races in server.cfg) and its tables.

## 1.57.0: locked street cars
Adds rsg-hotwire (after rsg-cartheft in server.cfg). It has no tables.

## 1.58.0: brightness of the emergency lights
rsg-sirens 1.1.0 has a table, `rsg_sirens_settings`. The recipe imports it.

## 1.59.0: realistic vehicle damage
Adds rsg-vehicledamage (after rsg-hotwire in server.cfg). It has no tables.

## 1.60.0: custom number plates
rsg-dealership 1.15.0 has a new table, `rsg_dealership_plates`. The recipe imports it.

## 1.62.0: darts
Adds rsg-darts (after rsg-carmeet in server.cfg). It has no tables.

## 1.63.0: golf
Adds rsg-golf (after rsg-darts in server.cfg). It has no tables.

## 1.67.0: shooting range
Adds rsg-range (after rsg-golf in server.cfg) with the tables `rsg_range_players` and `rsg_range_scores`. The weapon licence of rsg-weaponplant 1.4.0 now needs the test at the range.

## 1.68.0: object gizmo
Adds rsg-gizmo (after rsg-target in server.cfg). It has no tables.

## 1.70.0: arcades
Adds rsg-arcade (after rsg-helitours in server.cfg) with the tables `rsg_arcade`, `rsg_arcade_team` and `rsg_arcade_log`.

## 1.71.0: outdoor weed
Adds rsg-outdoorweed (after rsg-drugs in server.cfg) with the table `rsg_outdoorweed`.

## 1.72.0: video doorbells
rsg-housing 1.4.0 adds the table `rsg_housing_visits`. It needs rsg-voice 1.5.0 and rsg-phone 1.24.0.

## License
Copyright (C) 2026 RexShack. Released under the [GNU General Public License v3.0](LICENSE) (GPLv3). This covers the recipe itself. The resources it downloads have their own licences: every rsg resource is GPLv3, except rsg-ipl, which is MIT.
