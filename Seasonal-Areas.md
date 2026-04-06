# Seasonal Areas

ToC includes a real-world calendar-aware seasonal area system. When the server boots, `season.c` inspects the current date and automatically substitutes holiday versions of certain areas for their normal counterparts.

---

## How It Works

The loader calls `get_seasonal_area(filename)` for each entry in `area/area.lst`. If the current date falls within a holiday window, the function returns the path to the holiday override file; otherwise it returns the original filename.

Only **one version** of each area is loaded at any time — the seasonal override completely replaces the base area for the duration of the holiday.

The areas share vnum ranges intentionally. Because only one version loads at a time, there are no live vnum conflicts.

---

## Holiday Calendar

| Holiday | Date Range | Affected Areas |
|---------|-----------|----------------|
| Halloween | October (late) | Dresden, Limbo, Midennir |
| Christmas / Winter | December–January | Dresden, Limbo, Midennir, Midennir (xmas) |

---

## Area Files

| Base Area | Halloween Override | Christmas Override |
|-----------|-------------------|--------------------|
| `dresden.are` | `dresden_halloween.are` | `dresden_xmas.are` |
| `limbo.are` | `limbo_halloween.are` | `limbo_xmas.are` |
| `midennir.are` | `midennir_halloween.are` | `midennir_xmas.are` |

---

## Vnum Ranges

Each holiday variant shares the same vnum range as its base area. This is by design — they are mutually exclusive.

| Area | Vnum Range |
|------|-----------|
| Limbo | LI prefix |
| Dresden | QQ prefix |
| Midennir | MI prefix |

---

## Builder Notes

When creating a seasonal override:
1. Use **exactly the same vnum range** as the base area — the seasonal file completely replaces it.
2. Update `area.lst` if adding a new seasonal pair — but the seasonal files themselves are **not listed** in `area.lst` (the loader substitutes them transparently).
3. Rooms, mobs, and objects can be freely changed. Players who are in a seasonal area when the holiday ends will be relocated to a safe room on the next boot.

---

## Implementation

- **File:** `src/season.c` (569 lines)
- **Function:** `get_seasonal_area(const char *filename)` — called from `db.c` during area loading
- **Logic:** Reads `time()` and `localtime()` to determine the current month/day, then compares against hardcoded holiday windows

To change holiday date ranges, edit the window constants in `src/season.c`.

---

## Seasonal Files Not in `area.lst`

The following files exist on disk but are not listed in `area/area.lst` because the seasonal loader handles them transparently:

```
area/dresden_halloween.are
area/dresden_xmas.are
area/limbo_halloween.are
area/limbo_xmas.are
area/midennir_halloween.are
area/midennir_xmas.are
```
