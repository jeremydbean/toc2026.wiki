# #AREA Section

> **See also:** [Area Building Guide](area-building-guide) for the complete reference covering every section and flag.

---

## Format

```
#AREA   { min_level max_level } Author   Area Name~
```

**Fields:**

| Field | Description |
|-------|-------------|
| `{ min_level max_level }` | Suggested level range (e.g., `{ 5 15 }`). Use `{ 0 100 }` for a universal area. |
| `Author` | Your immortal name. No spaces — use underscores if needed. |
| `Area Name~` | The full area name shown to players, terminated with `~`. |

---

## Example

```
#AREA   { 10 25 } Drakk   City of Dresden~
```

Alignment matters for `areas` command display. Follow the format exactly:
- Column 1: `#AREA`
- Column 8: `{` level range `}`
- Column 16: Author name
- Column 24: Area name

---

## Rules

- Every area file must begin with `#AREA`.
- The tilde `~` terminates the area name string.
- The area name is **not** re-used elsewhere — it's purely for display in the `areas` command.
- Level range suggestions only; players can enter any area regardless of level.

---

## Tips

- Keep the area name concise — the `areas` command aligns columns at fixed widths.
- The author field is publicly visible. Use your main immortal name or alias.
- Use a descriptive, thematic name (e.g., "The Sunken Temple" rather than "temple1").

---

*For the full area file format including all sections, see the [Area Building Guide](area-building-guide).*
