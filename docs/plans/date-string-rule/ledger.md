---
class: gated
---

# Date-as-string Rule Ledger

Status: current (2026-12-11)

**Source:** docs/plans/date-string-rule/input.md

Delivers a rule that flags dates and timestamps manipulated as strings,
deterministic first and language by language, with an optional LLM step that
only adjusts confidence. Each milestone is its own branch and pull request.

M001 is a proof of concept: its false-positive evidence decides whether, and
in what shape, the broader implementation (M002–M005) proceeds. Those later
milestones are an outline, not a commitment; each is re-planned against
M001's evidence when it starts. They are tracked in issue #278.

## Milestone M001 — Python detection, tiers 1 and 2

**Vision:** `nfr-review run` on a Python repository reports formatted dates
that are sliced, split or compared as text, and non-zero-padded format
directives, with a measured false-positive rate on the regression corpus.
**Branch:** feat/date-string-rule-m001
**Status:** in-progress
**Demo:** a scan of a repository containing `dt.isoformat()[:10]` reports a
`date-string-manipulation` finding at that line; `gate` passes.

### Slice M001/S01 — Python collector extraction and rule

**Plan:** M001-S01-plan.md
**Validation:** format, unit, regression, discipline, gate
**Evidence:** evidence/M001-S01.md
**Status:** in-progress

**Definition of Done**

- [ ] The python-ast payload carries `date_string_ops` for slicing, splitting and ordering comparison of a date-to-text call result (tier 1) and of a local variable assigned from one in the same scope (tier 2)
- [ ] Non-zero-padded `strftime`/`strptime` directives (`%-X`, `%#X`) are extracted as tier 1
- [ ] Rule `date-string-manipulation` reports each extracted operation as an amber finding, with confidence by tier, and a green all-clear when there are none
- [ ] The rule has metadata and appears in the regenerated `site/src/data/rules.json`
- [ ] Each outcome above, and each known non-match, is locked by a named test case
- [ ] Regression snapshots are refreshed in the same commit as the rule, and every new finding in them is classified true or false positive in the evidence file
- [ ] A self-scan of this repository and a scan of the project virtualenv's `site-packages` are classified the same way in the evidence file

| ID | Item | Lands in | Verification | Status |
|---|---|---|---|---|
| D1 | Payload model for date-string operations | `collectors/payloads/python_ast.py` | `tests/test_python_date_string_ops.py` | `open` |
| D2 | Tier 1 extraction: slice, split, compare, unpadded format | `collectors/python_ast.py` | `tests/test_python_date_string_ops.py` | `open` |
| D3 | Tier 2 extraction: same-scope variable tracking | `collectors/python_ast.py` | `tests/test_python_date_string_ops.py` | `open` |
| D4 | Rule, metadata and catalogue entry | `rules/date_string_manipulation.py`, `rule_metadata.py`, `site/src/data/rules.json` | `tests/test_date_string_rule.py`; `discipline` | `open` |
| D5 | Snapshot refresh and false-positive classification | `tests/regression/snapshots/`, `evidence/M001-S01.md` | `regression`; evidence file | `open` |

## Milestone M002 — JavaScript/TypeScript and Java

**Vision:** the same tier 1 and 2 detection for JS/TS and Java, served by one
cross-language rule.
**Branch:** feat/date-string-rule-m002
**Status:** planned
**Demo:** `toISOString().slice(0, 10)` in a `.ts` file and
`LocalDateTime.now().toString().substring(0, 10)` in a `.java` file are both
reported by `date-string-manipulation`.

### Slice M002/S01 — Node.js collector extraction

**Depends:** M001/S01
**Validation:** format, unit, regression, gate
**Evidence:** evidence/M002-S01.md
**Status:** open

**Definition of Done**

- [ ] The nodejs-ast payload carries `date_string_ops` for `toISOString`, `toJSON`, `toLocale*String`, `toUTCString` and `toDateString` results that are sliced (`slice`, `substring`, `substr`), split or compared, at tiers 1 and 2
- [ ] Each outcome is locked by a named test case

| ID | Item | Lands in | Verification | Status |
|---|---|---|---|---|
| J1 | JS/TS date-string extraction | `collectors/nodejs_ast.py`, its payload module | collector tests | `open` |

### Slice M002/S02 — Java collector extraction

**Depends:** M001/S01
**Validation:** format, unit, regression, gate
**Evidence:** evidence/M002-S02.md
**Status:** open

**Definition of Done**

- [ ] The java-ast payload carries `date_string_ops` for `DateTimeFormatter.format`, `SimpleDateFormat.format` and `toString()` on `java.time` values that are passed to `substring`, `split` or `compareTo`, at tiers 1 and 2
- [ ] Unpadded `DateTimeFormatter`/`SimpleDateFormat` patterns (`H:mm`, `h:mm`, `d/M`) are extracted as tier 1
- [ ] Each outcome is locked by a named test case

| ID | Item | Lands in | Verification | Status |
|---|---|---|---|---|
| V1 | Java date-string extraction | `collectors/java_ast.py`, its payload module | collector tests | `open` |

### Slice M002/S03 — Cross-language rule

**Depends:** M002/S01, M002/S02
**Validation:** format, unit, regression, discipline, gate
**Evidence:** evidence/M002-S03.md
**Status:** open

**Definition of Done**

- [ ] `date-string-manipulation` reads Python, Node.js and Java evidence through `rules/_cross_language.py`, keeping its rule ID and finding shape
- [ ] Regression snapshots are refreshed in the same commit and new findings are classified in the evidence file

| ID | Item | Lands in | Verification | Status |
|---|---|---|---|---|
| X1 | Rule reads all three languages | `rules/date_string_manipulation.py` | rule tests; `regression` | `open` |

## Milestone M003 — Name-based tier and LLM adjudication

**Vision:** tier 3 candidates (date-like names only) are reported at low
confidence, and an optional LLM step raises or lowers their confidence
without adding or removing findings.
**Branch:** feat/date-string-rule-m003
**Status:** planned
**Demo:** with no LLM configured the output equals the deterministic output;
with one configured only confidence and the summary note differ.

### Slice M003/S01 — Tier 3 extraction

**Depends:** M002/S03
**Validation:** format, unit, regression, gate
**Evidence:** evidence/M003-S01.md
**Status:** open

**Definition of Done**

- [ ] Slicing, splitting and ordering comparison of identifiers whose names match a documented date-like pattern are extracted as tier 3 in Python, Node.js and Java
- [ ] Tier 3 findings are amber with confidence at or below 0.5
- [ ] New findings are classified in the evidence file

| ID | Item | Lands in | Verification | Status |
|---|---|---|---|---|
| N1 | Name-based candidates | the three collectors | collector tests; `regression` | `open` |

### Slice M003/S02 — LLM adjudication

**Depends:** M003/S01
**Validation:** format, unit, regression, gate
**Evidence:** evidence/M003-S02.md
**Status:** open

**Definition of Done**

- [ ] Tier 3 candidates, with their enclosing function as context, are sent in one batched LLM request modelled on `rules/pii_logging.py`
- [ ] The LLM verdict only changes confidence and appends a note to the summary; the set of findings is identical with and without an LLM
- [ ] Without an LLM, or on any LLM error, the rule returns the deterministic result
- [ ] Each behaviour is locked by a test using a stub LLM client

| ID | Item | Lands in | Verification | Status |
|---|---|---|---|---|
| L1 | Confidence-only LLM adjudication | `rules/date_string_manipulation.py` | rule tests with stub client | `open` |

## Milestone M004 — Go and C#

**Vision:** tier 1 and 2 detection for Go and C#.
**Branch:** feat/date-string-rule-m004
**Status:** planned
**Demo:** `t.Format(time.RFC3339)[:10]` in Go and `DateTime.Now.ToString("s").Substring(0, 10)`
in C# are reported.

### Slice M004/S01 — Go and C# extraction

**Depends:** M002/S03
**Validation:** format, unit, regression, gate
**Evidence:** evidence/M004-S01.md
**Status:** open

**Definition of Done**

- [ ] The go-ast and csharp-ast payloads carry `date_string_ops` at tiers 1 and 2, and the rule reads them
- [ ] New findings are classified in the evidence file

| ID | Item | Lands in | Verification | Status |
|---|---|---|---|---|
| G1 | Go extraction (`Format`, unpadded layouts such as `"3:04"`) | `collectors/go_ast.py` | collector tests | `open` |
| C1 | C# extraction (`ToString(...)`, `ToShortDateString` …) | `collectors/csharp_ast.py` | collector tests | `open` |

## Milestone M005 — Date fields typed as text

**Vision:** a design-level rule reports data-model fields whose names say
date or time but whose declared type is a string.
**Branch:** feat/date-string-rule-m005
**Status:** planned
**Demo:** a Pydantic model with `created_at: str` produces one finding for
that field.

### Slice M005/S01 — Text-typed date fields

**Depends:** M001/S01
**Validation:** format, unit, regression, discipline, gate
**Evidence:** evidence/M005-S01.md
**Status:** open

**Definition of Done**

- [ ] A new rule reports Python class fields with a date-like name and a `str` type, using the `classes[].fields[].type` the python-ast collector already extracts; Java is included if its collector exposes field types (to be checked when this slice is planned)
- [ ] The rule has metadata and a `rules.json` entry
- [ ] New findings are classified in the evidence file

| ID | Item | Lands in | Verification | Status |
|---|---|---|---|---|
| F1 | Text-typed date field rule | new rule module | rule tests; `regression` | `open` |
