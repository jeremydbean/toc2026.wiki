# #HELPS Section

> **See also:** [Area Building Guide](area-building-guide) for the complete reference.

The `#HELPS` section is optional. It adds help entries accessible via the `help` command in-game. Most areas don't need one, but it's useful for castle/guild areas where players need background lore.

---

## Format

```
#HELPS
<level> <keywords>~
<help text>
~

0 $~
```

**Fields:**

| Field | Description |
|-------|-------------|
| `level` | Minimum character level to read this help. Negative values hide the keywords (useful for opening screens). |
| `keywords~` | Space-separated keywords that trigger this help entry, terminated with `~`. |
| Help text | Free-form text. Terminated with `~` on its own line. |
| `0 $~` | Terminates the `#HELPS` section. |

---

## Example

```
#HELPS
-1 GREETING WELCOME~
.
     *** Welcome to the City of Dresden! ***

Type 'help newbie' to get started.
~

50 AREA-LORE DRESDEN-LORE~
Dresden is one of the oldest cities in the realm, founded by ...
~

0 $~
```

---

## Notes

- A **negative level** suppresses the keyword in help searches. This is the standard way to create an entry that is only shown at login (like greeting screens).
- A help text beginning with `.` strips the leading dot during display. This prevents the usual leading-whitespace removal, allowing formatted screens with exact spacing.
- All strings end with `~`. Forgetting the tilde causes the area file to fail loading.
- You can have as many help entries as needed before the `0 $~` terminator.
- The section must start with `#HELPS` even if empty (then just `0 $~` on the next line).

---

*For the full area file format, see the [Area Building Guide](area-building-guide).*
