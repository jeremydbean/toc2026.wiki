# #SHOPS Section

> **See also:** [Area Building Guide](area-building-guide) for the complete reference.

The `#SHOPS` section defines shopkeepers — which mobs are shop-enabled, what item types they buy, and their buy/sell price markups and hours.

---

## Format

```
#SHOPS
<mob_vnum> <trade0> <trade1> <trade2> <trade3> <trade4>  <buy%> <sell%>  <open_hour> <close_hour>
0
```

**Fields:**

| Field | Description |
|-------|-------------|
| `mob_vnum` | Vnum of the shopkeeper mob. Every mob with this vnum becomes a shopkeeper. |
| `trade0`–`trade4` | Item type numbers the shopkeeper will **buy** from players. Set unused slots to `0`. |
| `buy%` | Buy markup (100 = list price, 150 = 50% markup). Should be ≥ 100. |
| `sell%` | Sell markdown (100 = list price, 75 = 25% markdown). Should be ≤ 100. |
| `open_hour` | Hour the shop opens (0–23). |
| `close_hour` | Hour the shop closes (0–23). Use `0 23` for 24-hour shops. |

The section ends with a single `0` on its own line.

---

## Example

```
#SHOPS
QQ00 2 3 4 10 0  105 15  0 23    ; The Wizard
QQ01 0 0 0 0 0   110 100 0 23    ; The Baker
QQ02 1 8 13 15 19 150 40 0 23    ; The Grocer
QQ03 5 0 0 0 0   130 40  0 23    ; The Weaponsmith
QQ04 9 0 0 0 0   100 50  0 23    ; The Armourer
QQ06 22 0 0 0 0  120 90  6 22    ; The Captain
0
```

---

## Item Types (trade values)

These are the numeric item types used in the `trade0`–`trade4` fields:

| Type | Number |
|------|--------|
| ITEM_LIGHT | 1 |
| ITEM_SCROLL | 2 |
| ITEM_WAND | 3 |
| ITEM_STAFF | 4 |
| ITEM_WEAPON | 5 |
| ITEM_TREASURE | 6 |
| ITEM_ARMOR | 7 |
| ITEM_POTION | 8 |
| ITEM_CLOTHING | 9 |
| ITEM_FURNITURE | 10 |
| ITEM_TRASH | 11 |
| ITEM_CONTAINER | 12 |
| ITEM_DRINK_CON | 13 |
| ITEM_KEY | 14 |
| ITEM_FOOD | 15 |
| ITEM_MONEY | 16 |
| ITEM_BOAT | 17 |
| ITEM_CORPSE_NPC | 23 |
| ITEM_PILL | 24 |
| ITEM_MAP | 25 |
| ITEM_SCUBA_GEAR | 26 |

---

## What Shopkeepers Sell

A shopkeeper sells exactly the objects loaded for it via `G` reset commands in `#RESETS`. These replenish automatically. If a player sells an item to a shopkeeper, the shopkeeper keeps it for resale (but sold items do not replenish on their own).

---

## Builder Tips

- Use `ACT_SENTINEL` on shopkeeper mobs so they stay in their room.
- Make shopkeepers immune to attacks (`IMM` flags) and `ACT_NOPURGE` to prevent accidental purging.
- For a 24-hour shop: `open_hour = 0`, `close_hour = 23`.
- Comments after `close_hour` are allowed and recommended for clarity.

---

*For the full area file format, see the [Area Building Guide](area-building-guide).*
