# Oldenburg Eight-Characteristic Audit

**Impact:** HIGH  
**Tags:** oldenburg, audit, third-place-criteria, diagnostics

## When to use

Evaluating any candidate third place—café, garden, station, library, park, digital layer.

## How

1. Score each characteristic: neutral ground, leveller, easy access, regulars, low profile, playful, home away from home, conversation primary.
2. Count passes; Dolley's gardens used 8/8 as authentic third-place threshold.
3. Identify weakest link (usually access, leveller, or conversation primacy).

### Decision flow

```mermaid
flowchart TD
A["Score all eight characteristics"] --> B["Count passes"]
B --> C{"Conversation primary and neutral ground both pass?"}
C -- No --> F["Does not meet the threshold: identify the weakest link"]
C -- Yes --> D{"Score at least 6 of 8?"}
D -- No --> F
D -- Yes --> E["Meets the third-place threshold"]
```

## Pass threshold

Score ≥6 with **conversation** and **neutral ground** mandatory before calling it a third place.

## Trade-offs

Strict audit excludes useful "club-like" spaces that still build bonding capital.

## References

- [rtp-ch01-rethinking-third-places.md](../references/book-summaries/rtp-ch01-rethinking-third-places.md)
- [rtp-ch08-community-gardens.md](../references/book-summaries/rtp-ch08-community-gardens.md)
- [references/cheatsheet.md](../references/cheatsheet.md)
