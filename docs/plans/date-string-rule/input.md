# Input — dates and timestamps handled as strings

Status: accepted by the owner (2026-12-11)

## Problem

Code that treats a formatted date or timestamp as an ordinary string works in
testing and then breaks in production. Typical failures:

- A fixed-width slice of a time string cuts the wrong characters when the hour
  has one digit (`"9:05"` against `"10:05"`), so times before 10am are
  truncated or mis-sorted.
- Lexicographic comparison or sorting of date strings is only correct for
  zero-padded, same-timezone ISO 8601 text; `"9:00" > "10:00"` as strings.
- `isoformat()` / `toISOString()` output sliced to a date silently returns the
  UTC date, not the local one.
- Parsing by `split(" ")` / `split(":")` breaks on any format, locale or
  timezone-suffix change.
- Non-zero-padded format directives (`%-H`, `%-d`, `%#H`) are platform
  specific (`%-` is glibc-only, `%#` Windows-only) and produce variable-width
  text that later slicing and comparison then mishandle.

## Patterns to detect

| # | Pattern | Example |
|---|---|---|
| 1 | Slicing / substring of a formatted date | `dt.isoformat()[:10]`, `toISOString().slice(0, 10)` |
| 2 | Ordering comparison or sorting of date strings | `if start_str < end_str` |
| 3 | Splitting a timestamp into fields | `ts.split(" ")[1].split(":")[0]` |
| 4 | Building a timestamp by concatenation | `f"{y}-{m}-{d}"`, `date + " " + time` |
| 5 | Non-zero-padded format directives | `%-H`, `%-I`, Java `H:mm` |
| 6 | Date fields typed as text in data models | Pydantic `created_at: str`, Java `String createdDate` |

## Approach (owner's preference)

Deterministic detection first, accepting some false positives; an optional
LLM step may reduce them but must never be required.

- Language collectors extract candidate operations into their payloads; one
  rule turns them into findings (the existing collector → payload → rule
  pipeline).
- Each candidate carries a **tier**:
  - **Tier 1** — the operand is directly the result of a date-to-text call
    (`isoformat`, `strftime`, `toISOString`, `DateTimeFormatter.format`, …),
    or the format string itself is unpadded. Near-zero false positives.
  - **Tier 2** — as tier 1, but through a local variable assigned from such a
    call in the same function.
  - **Tier 3** — only the name looks date-like (`*_date`, `*At`, `ts`,
    `timestamp`). Noisy.
- The LLM step follows `src/nfr_review/rules/pii_logging.py`: deterministic
  pre-filter, a batched LLM verdict per candidate, regex-only fallback when no
  LLM is configured. It may only adjust confidence (never add or remove
  findings), and only tier 3 (perhaps tier 2) is sent to it.
- Existing inline suppression (`# nfr-review:skip(<rule-id>)`) covers
  accepted cases.

## Sequencing

1. Python, tiers 1 and 2, no LLM — prove the signal and measure false
   positives on the regression corpus and a self-scan.
2. JavaScript/TypeScript and Java.
3. Tier 3 plus LLM adjudication.
4. Go and C#.
5. Design-level rule for date fields typed as text (pattern 6).

Every slice that changes rule output refreshes the regression snapshots in the
same commit.
