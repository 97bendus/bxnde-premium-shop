# Changelog

## [2.3.1] - 2026-12-20

### Fixed
- Pages can no longer stay empty when you switch between them very fast.
- Small windows without a logo do not show the same icon twice in the header.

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

## [2.1.0] - 2026-12-20

### Changed
- New shop layout: menu in groups (Shop, Membership, Rewards, Account) that can be folded
- Home page with a banner, quick overview (balance, loyalty, spent, streak), daily reward and VIP cards
- Big picture cards with category, badge and status; click opens a details window with contents, limit, test drive and buy
- Search, sorting (price, name) and category filter on every product page
- Point packs page: what the points are, how a purchase arrives, big pack cards and a "How does it work?" part
- Web store packages are matched without case and spaces, so names like "2500 PP" work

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
