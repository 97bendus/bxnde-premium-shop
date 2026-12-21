# Changelog

## [2.6.0] - 2026-12-21

### Added
- `/addpp <server id> <amount> [reason]`: staff with the players right (or the console) give premium points to an online player. The command name can be changed in the settings.

### Changed
- Smoother click animation: it always plays to the end, also when the window or the page changes, and pressed buttons come back softly.

### Fixed
- Codes of free orders (100% coupon, price 0) are accepted again.

### Files
- `CHANGELOG.md`, `README.md`, `fxmanifest.lua`
- `locales/en.json`, `locales/hu.json`
- `server/modules/admin.lua`
- `server/modules/codes.lua`
- `server/modules/settings.lua`
- `shared/defaults.lua`
- `web/*`

## [2.5.0] - 2026-12-20

### Added
- The "Open a ticket" button can open a ticket right away with your Discord bot. The player sees the name and the link of the ticket in the shop.
- New setting "Tickets with the Discord bot" (off by default: the button opens the Discord link as before). The README shows how to connect a bot.
- New Discord log category for tickets.

### Files
- `CHANGELOG.md`, `README.md`, `fxmanifest.lua`
- `client/modules/nui.lua`
- `locales/en.json`, `locales/hu.json`
- `server/modules/database.lua`, `server/modules/logs.lua`, `server/modules/settings.lua`
- `server/modules/tickets.lua` (new)
- `shared/defaults.lua`
- `web/*`

## [2.4.1] - 2026-12-20

### Fixed
- Web store codes work when the store sends only the number of the package ("25000" for "25000 PP"). Codes that were already created work too.
- `OpenShop(page)` always stays on the page. The tutorial no longer starts there and leads back to the start page.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `server/modules/codes.lua`
- `web/*`

## [2.4.0] - 2026-12-20

### Added
- New daily page: a calendar of 7 to 31 days, gifts for the time played today, one free spin a day and personal discounts.
- New reward type "Discount": the player switches it on and the next purchase gets cheaper (not for VIP). It also works for coupons.
- Settings panel, Daily page: number of days, playtime gifts and the prizes of the spin with their chances.
- `OpenShop(page)`: other scripts can open the shop on a page, for example `coins`.

### Changed
- The test drive has its own panel on the right side, in the middle of the screen. It is no longer at the bottom.
- VIP moved to the Shop group of the menu.
- The Upgrades and Storage pages are off by default. You can switch them on in the settings panel.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `client/modules/api.lua`, `client/modules/nui.lua`, `client/modules/shop.lua`, `client/modules/testdrive.lua`
- `locales/en.json`, `locales/hu.json`
- `server/modules/daily.lua`, `server/modules/database.lua`, `server/modules/rewards.lua`, `server/modules/settings.lua`, `server/modules/shop.lua`, `server/modules/testdrive.lua`
- `shared/defaults.lua`
- `web/*`

## [2.3.1] - 2026-12-20

### Fixed
- Pages can no longer stay empty when you switch between them very fast.
- Small windows without a logo do not show the same icon twice in the header.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `web/*`

## [2.3.0] - 2026-12-20

### Added
- Player tutorial in the shop. It starts the first time and can be started again from the toolbar.
- Redeem page rebuilt: paste button, format check, where codes come from, last codes and help.
- Daily page: countdown to the next reward and tips.
- VIP page: your status and a table that compares the tiers.
- Product pages: number tiles, test drive and limit info, and a "what I can afford" filter.
- Start page: categories and new arrivals.
- History: totals, filter and search.
- Collect page: collect everything with one button.
- Settings panel, Content page: faction upgrade cards.

### Changed
- Faction upgrades are ordered with a Discord ticket now. They are not products any more. Old faction products stay in the panel, switched off.
- The shop window code is split into smaller files.

### Note
- Use bxnde-bridge 0.27.1 if you set a garage for bought vehicles. Older versions could fail to save the car.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `locales/en.json`, `locales/hu.json`
- `server/modules/products.lua`, `server/modules/settings.lua`, `server/modules/shop.lua`
- `shared/defaults.lua`
- `web/*`

## [2.2.0] - 2026-12-20

### Added
- The pages of the old shop are back: Upgrades, Storage, Faction upgrades, Custom things, Estates, Loyalty, Favorites and My rewards.
- New product kinds: upgrade, storage and faction.
- New reward type "manual": staff hands it over. Each purchase sends a card to the new "manual" Discord log.
- Loyalty levels by total spent points, with perks and a progress bar.
- Custom and estate cards with a ticket button that opens the Discord link.
- Questions and answers at the bottom of the point packs page.
- Heart button on products. Favorites are kept on the player's PC.
- Settings panel: new Content page for loyalty levels, custom and estate cards and questions.
- Shared UI kit: optional narrower and taller window (`compact`). The shop uses it, the settings panel stays wide.

### Changed
- Sidebar groups like the old shop: Shop, Membership, Rewards, Special, Account.
- The side card shows only the balance and the VIP. Loyalty points moved to the Loyalty page.

### Files
- fxmanifest.lua
- shared/defaults.lua
- server/modules/logs.lua
- server/modules/rewards.lua
- server/modules/settings.lua
- server/modules/shop.lua
- locales/en.json
- locales/hu.json
- web/* (Shop, Content, Config, Products views, shared pieces, types, UI kit)

## [2.1.0] - 2026-12-20

### Changed
- New shop layout: menu in groups (Shop, Membership, Rewards, Account) that can be folded
- Home page with a banner, quick overview (balance, loyalty, spent, streak), daily reward and VIP cards
- Big picture cards with category, badge and status; click opens a details window with contents, limit, test drive and buy
- Search, sorting (price, name) and category filter on every product page
- Point packs page: what the points are, how a purchase arrives, big pack cards and a "How does it work?" part
- Web store packages are matched without case and spaces, so names like "2500 PP" work

### Files
- `fxmanifest.lua`, `CHANGELOG.md`
- `server/modules/codes.lua`
- `locales/hu.json`, `locales/en.json`
- `web/*`

## [2.0.0] - 2026-12-20

Full rewrite on the bxnde layout.

### Added
- New shop window: home page, a page for every kind, search, category filter, featured offers
- Products with purchase limits, badges, pictures and any number of rewards (items, weapons, vehicles, points, VIP)
- Crates with weighted rewards (off by default)
- VIP tiers with discount and daily bonus
- Test drive in an own world
- Collect page for rewards that did not fit
- Loyalty points
- 7 day daily reward
- Point packs that open the web store
- Coupons with use limit and expiry
- Staff panel: overview with charts, products, players, codes
- Permission per action, Discord logs, server side security
- Exports and events (see README)
- Hungarian and English

### Changed
- Everything is set in game; no config file
- New tables `bxnde_premium_shop_*`; balances and codes of 1.x are copied once

### Files
- `fxmanifest.lua`
- `shared/defaults.lua`, `shared/utils.lua`
- `server/main.lua`, `server/custom.lua`, `server/content.lua`, `server/security.lua`, `server/permissions.lua`, `server/discord.lua`
- `server/modules/admin.lua`, `api.lua`, `codes.lua`, `database.lua`, `logs.lua`, `migrate.lua`, `products.lua`, `rewards.lua`, `settings.lua`, `shop.lua`, `testdrive.lua`, `users.lua`, `version.lua`
- `client/main.lua`, `client/custom.lua`
- `client/modules/api.lua`, `nui.lua`, `shop.lua`, `state.lua`, `testdrive.lua`
- `locales/hu.json`, `locales/en.json`
- `types/premium-shop.lua`
- `web/*`
