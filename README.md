<div align="center">

# bxnde-premium-shop

**Premium shop with VIP tiers, test drives, daily rewards, coupons and web store codes — all set in game.**

![version](https://img.shields.io/badge/version-2.6.0-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-HU%20%2F%20EN-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

</div>

> [!NOTE]
> This repository is the public documentation of the resource. The resource itself is distributed through the Cfx.re asset escrow; its source code is not public.

Premium shop for FiveM: players spend premium points on vehicles, weapons, items, packages and VIP tiers, claim a daily reward, redeem web store and coupon codes. There is no config file: everything is set in game on the `/premiumconfig` panel.

## Features

- **Shop** (`/premiumshop`, optional key, optional radial entry): home page with featured offers, a page for every kind (vehicles, weapons, items, packages, VIP, upgrades, storage, crates), a player tutorial, search, category filter and favorites
- **Products**: name, description, category, price, badge, picture (vehicle and item pictures by default), order, visibility, purchase limit per character (forever or for a number of days)
- **Rewards**: items, weapons, vehicles (into the garage), premium points and VIP, any number per product
- **Crates** (off by default): one random reward by weight, the chances are shown on the card
- **VIP tiers**: discount on every product and a daily bonus; the same tier gets longer, another tier replaces the old one
- **Test drive**: the player tries the vehicle in an own world at a set place for a set time, then goes back
- **Delivery**: rewards that do not fit in the inventory wait on the Collect page
- **Loyalty points**: part of every purchase comes back and can be changed to premium points
- **Loyalty levels**: levels by total spent points with perks and a progress bar
- **Made to order**: custom things and estates as cards with a ticket button (Discord link, or a ticket opened right away by your Discord bot)
- **Manual rewards**: upgrades and storage can give a "manual" reward that staff hands over, with its own Discord log
- **Content page** in the settings panel: loyalty levels, custom and estate cards, questions of the point packs page
- **Daily rewards**: a 7 to 31 day calendar, gifts for playtime, one free spin a day and personal discounts
- **Point packs**: shown with price and bonus; the Buy button opens the web store (or the own link of the pack)
- **Web store codes**: Tebex calls a console command after a payment, the player redeems the code in the shop
- **Coupons**: codes with gifts, use limit, expiry, once per character
- **Staff panel**: overview with charts, products, players (points, VIP, history), codes (create, search, delete)
- **Permission per action**: settings, products, players, codes. Each rule takes ACE permissions, framework groups and jobs (`police` or `police:2`)
- **Several Discord webhooks**, each with its own name, colour and categories
- **Server side security**: session token on every request, rate limit, payload checks, violations are logged and can kick
- 6 layouts, accent colours and a custom logo, personal theme of the player
- Hungarian and English (missing keys fall back to English)

## Requirements

- [oxmysql](https://github.com/overextended/oxmysql)
- bxnde-bridge 0.27.0 or newer (`AddOwnedVehicle` for vehicle rewards)
- A framework: QBCore, Qbox, ESX or qs-core
- OneSync

## Installation

1. Put the folder in your resources, for example `resources/[bxnde]/bxnde-premium-shop`. Keep the folder name.
2. `server.cfg`, after the framework and bxnde-bridge:
   ```cfg
   ensure oxmysql
   ensure bxnde-bridge
   ensure bxnde-premium-shop
   ```
3. Open `/premiumconfig` in game. The tables are created by the script: `bxnde_premium_shop_settings`, `bxnde_premium_shop_products`, `bxnde_premium_shop_users`, `bxnde_premium_shop_log`, `bxnde_premium_shop_codes`, `bxnde_premium_shop_redeems`, `bxnde_premium_shop_deliveries`.

Coming from 1.x: balances, loyalty points and codes of the old tables are copied once on the first start. The old tables are not changed.

## Web store (Tebex)

1. In Tebex add a game server command to the package (the command name can be changed in the panel):
   ```
   create_pont {transaction} {id} {username} {price} {date} {email} {ip} {packageName}
   ```
   Only the transaction, the buyer name, the price and the package are stored.
2. On the Point packs page add a pack whose package name is exactly the Tebex package name.
3. After the payment the code is created; the player types it on the Redeem page.

Set the web store link on the Shop page: the Buy buttons of the point packs open it.

## Commands

| Command | What it does |
|---|---|
| `/premiumshop` | The shop |
| `/premiumconfig` | Settings and staff panel |
| `/addpp <server id> <amount> [reason]` | Gives points to an online player (needs the Players permission; the console may always use it) |
| `create_pont` | Server console only: creates a web store code |
| `bxnde-premium-shop:resetperms` | Server console: resets the permissions |

The commands and the shop key can be changed in the panel. The `bxnde-premium-shop.admin` ACE always allows everything.

## Permissions

| Action | What it allows |
|---|---|
| `config` | Settings, VIP, point packs, daily reward, coupons |
| `products` | Create, edit and delete products |
| `players` | Give and take points and VIP, see history |
| `codes` | Create, delete and search point codes |

## Security

Every request goes through `server/security.lua`: session token, rate limit, smallest gap per request, payload checks. The client only sends ids; prices, discounts, limits and rewards are checked on the server. Violations are logged (console and the `security` Discord category) and kick after the set number.

## Customisation

`client/custom.lua` and `server/custom.lua` are not escrowed. Returning `false` from a `Can*` hook cancels the action.

- Server: `CanOpenShop(src)`, `CanBuy(src, product, price)`, `CanTestDrive(src, model)`, `OnSecurityViolation(src, kind, detail, count)`

## Tickets with a Discord bot

Switch on "Tickets with the Discord bot" in the settings panel (Shop page). The button then writes a row into the table `bxnde_premium_shop_tickets` and waits 12 seconds for the bot:

1. Read the rows with `status = 'pending'` every 1-2 seconds and set `status = 'working'`.
2. Open the ticket for `discord_id`. `subject`, `category`, `detail`, `name` (character), `pp` and `vip` tell what it is about.
3. Set `status = 'done'` with `url` and `channel`. Set `existing = 1` when the player already had this ticket.
4. On a problem set `status = 'error'` with `error` = `not_member`, `limit` or `failed`.

The bot only needs `SELECT` and `UPDATE` on this table. Rows nobody took become `expired`.

## Server exports

```lua
exports['bxnde-premium-shop']:GetPoints(target)                  -- target: server id or identifier
exports['bxnde-premium-shop']:AddPoints(target, amount, reason)
exports['bxnde-premium-shop']:RemovePoints(target, amount, reason) -- false when not enough
exports['bxnde-premium-shop']:GetVip(target)                     -- VIP tier ({ id, name, color, discount, daily, untilTs }) or nil
exports['bxnde-premium-shop']:HasVip(target, tier)               -- tier optional
exports['bxnde-premium-shop']:GiveVip(target, tier, days)
exports['bxnde-premium-shop']:RemoveVip(target)
exports['bxnde-premium-shop']:GiveRewards(src, rewards, source)  -- same reward list as the products
exports['bxnde-premium-shop']:GetProducts()
exports['bxnde-premium-shop']:CreateCode(code, points, note)
exports['bxnde-premium-shop']:OpenShop(src)
```

## Client exports

```lua
exports['bxnde-premium-shop']:OpenShop('coins') -- the page is optional
exports['bxnde-premium-shop']:IsOpen()
exports['bxnde-premium-shop']:IsTestDriving()
```

## Events

```lua
-- server
AddEventHandler('bxnde-premium-shop:server:purchased', function(src, productId, price) end)
AddEventHandler('bxnde-premium-shop:server:pointsChanged', function(identifier, change) end)
AddEventHandler('bxnde-premium-shop:server:vipChanged', function(identifier, tier, expires) end)   -- tier nil = removed
AddEventHandler('bxnde-premium-shop:server:productSaved', function(product) end)
AddEventHandler('bxnde-premium-shop:server:productDeleted', function(productId) end)
AddEventHandler('bxnde-premium-shop:server:settingsSaved', function(settings) end)
-- client
TriggerEvent('bxnde-premium-shop:client:open')                                                      -- opens the shop
AddEventHandler('bxnde-premium-shop:client:menuOpened', function(view) end)
AddEventHandler('bxnde-premium-shop:client:menuClosed', function(view) end)
AddEventHandler('bxnde-premium-shop:client:refresh', function(first) end)                           -- settings synced
```

---

<div align="center"><sub><b>bxnde</b> · FiveM scripts · no config files, everything in game</sub></div>
