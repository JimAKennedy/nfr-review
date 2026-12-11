# M001/S01 design — Python date-string extraction and rule

Status: approved (2026-12-11)

Slice: M001/S01 in `docs/plans/date-string-rule/ledger.md` (rows D1–D5).
Background and the full pattern list: `docs/plans/date-string-rule/input.md`.

## This slice is a proof of concept

M001/S01 exists to prove that the deterministic signal is worth having before
the broader implementation (milestones M002–M005: more languages, the
name-based tier, LLM adjudication, text-typed fields) is built. Its main
output, besides the rule itself, is the false-positive classification in
`evidence/M001-S01.md`. That evidence decides whether, and in what shape, the
broader implementation goes ahead; the design choices below are deliberately
the narrowest that can answer that question, and may be revisited for M002.

## Scope

In: Python only; tiers 1 and 2; operations *slice*, *split*, *compare*, and
*unpadded-format*. Out (later milestones): concatenation-built timestamps
(too many legitimate `"Generated at " + dt.isoformat()` messages without an
LLM), sorting, name-only tier 3, the LLM step, other languages, text-typed
fields.

## Where it fits

The existing pipeline is: language collector → typed payload per file →
rules read payloads. This slice adds one list to the python-ast payload and
one rule that reads it, the same shape as `async_calls` and
`rules/python_async_fire_forget.py`.

## Payload

New model in `src/nfr_review/collectors/payloads/python_ast.py`:

```python
class PythonDateStringOp(BasePayload):
    op: str  # "slice" | "split" | "compare" | "unpadded-format"
    tier: int  # 1 or 2
    source: str  # producer (see below), or "strftime"/"strptime" for unpadded-format
    variable: str  # tier 2: the local variable name; otherwise ""
    detail: str  # unpadded-format: the directive, e.g. "%-H"; otherwise ""
    line: int  # 1-based
```

`source` names the producer: `isoformat`, `strftime`, `ctime`, `asctime` or
`str(datetime)` (see "Date-to-text producers").

`PythonAstFilePayload` gains
`date_string_ops: list[PythonDateStringOp] = Field(default_factory=list)`.
The default keeps every existing test and fixture that builds a payload
without the key valid.

**Collector version stays `0.2.0`.** The change is additive with an empty
default, and every python-ast finding in the regression snapshots records
`collector_version`; a bump would add ~550 unrelated snapshot lines and bury
the new findings that this slice has to classify by hand.

## Detection

### Date-to-text producers (tier 1 operands)

A node is a *producer* when, after unwrapping `parenthesized_expression`:

- it is a `call` whose `function` is an `attribute` whose final name is one of
  `isoformat`, `strftime`, `ctime`, `asctime` — `source` is that name; or
- it is a `call` to the identifier `str` with exactly one argument, and that
  argument is a `call` whose `function` is an `attribute` whose final name is
  one of `now`, `utcnow`, `today`, `fromtimestamp`, `utcfromtimestamp`,
  `fromisoformat` — `source` is `str(datetime)`.

### Operations

| op | tree-sitter shape | operand checked |
|---|---|---|
| `slice` | `subscript` whose `subscript` child is a `slice` node | the `value` field |
| `split` | `call` whose `function` is an `attribute` named `split`, `rsplit`, `partition` or `rpartition` | that attribute's `object` field |
| `compare` | `comparison_operator` containing an operator token `<`, `<=`, `>` or `>=` | every named child that is not an operator |
| `unpadded-format` | `call` whose function is an `attribute` or `identifier` named `strftime` or `strptime`, with a `string` argument matching `%[-#][A-Za-z]` | the string argument |

One operation is recorded per matching node; nested shapes do not double
count because each op checks only its direct operand (for
`dt.isoformat()[:10] < x`, the comparison's operand is the subscript, not a
producer, so only `slice` is recorded).

### Tier 2: same-scope variables

A *scope* is the nearest enclosing `function_definition`, or the module.
Within one scope, a name is *bound to a producer* when:

1. it is the `left` of at least one `assignment` whose `left` is a plain
   `identifier` and whose `right` is a producer, and
2. every `assignment`, `augmented_assignment` or `for` target binding that
   name in the same scope has a producer on the right.

An operation whose operand is an `identifier` bound to a producer in the
operation's own scope is recorded at tier 2, with `variable` set and
`source` set to the producer of the first binding. Rule 2 drops names that are
ever rebound to something else, trading a few misses for no flow analysis.
Names from an outer scope are not followed.

## Rule

`src/nfr_review/rules/date_string_manipulation.py`, a
`FieldRule[PythonAstFilePayload]` (auto-registers via `__init_subclass__`):

- `id = "date-string-manipulation"` — language neutral, because M002/S03
  makes the same rule cross-language
- `collector_name = "python-ast"`, `evidence_kind = "python-ast-file"`,
  `required_tech = ["python"]`, `band = 1`
- One amber `Hit` per operation, `pattern_tag = f"date-string-{op}"`,
  locator `f"{file_path}:{line}"`

| op | severity | tier 1 confidence | tier 2 confidence |
|---|---|---|---|
| slice, split, compare | medium | 0.85 | 0.7 |
| unpadded-format | low | 0.9 | — |

Summaries (`{v}` is the variable, tier 2 only):

- slice/split/compare, tier 1: `Formatted date handled as text: {verb} the result of {source}()`
- tier 2: `Formatted date handled as text: {verb} \`{v}\` (from {source}())`
- `{verb}` is `slicing`, `splitting` or `string-comparing`
- unpadded-format: `Non-zero-padded date directive {detail} in {source}()`

`source` already reads `str(datetime)` for that producer, so the summary
renders it with `()` only when `source` does not already end in `)`.

Recommendations:

- slice / split: "Keep the value as a datetime and use its attributes (.date(), .hour) or parse with datetime.strptime/fromisoformat; never cut formatted text by position."
- compare: "Compare datetime objects, not their text; string order is only correct for zero-padded, same-timezone ISO 8601."
- unpadded-format: "Use zero-padded directives (%H, %d, %m); %- is glibc-only, %# is Windows-only, and variable-width output breaks later slicing and sorting."

Metadata: severity `medium`, category `reliability`, tags
`["python", "datetime", "correctness"]`, compliance
`["ISO 25010:Reliability"]`.

## Validation of the signal

The regression corpus already includes Python repositories (`httpx`, `rich`,
and Python services in `microservices-demo`, `opentelemetry-demo`,
`awesome-compose`). Every new `date-string-manipulation` line in the
refreshed snapshots, every finding from a self-scan of this repository, and
every finding from a scan of the project virtualenv's `site-packages` is
classified true or false positive in `evidence/M001-S01.md`. A false
positive pattern either gets a negative test and a fix in this slice or is
recorded there as a known limitation for M003.

### Pre-planning probe (2026-12-11)

A prototype of exactly the detection above was run before this design was
approved:

| Corpus | Python files | Operations found |
|---|---|---|
| Regression corpus (`.regression-repos/`) and `src/` | 645 | 0 |
| The project virtualenv's `site-packages` | 8,183 | 4 |

The four were `toml/encoder.py` (`v.isoformat()[:-6]`, tier 1 slice),
`scancode/outdated.py` (`release_date.isoformat().partition('T')`, tier 1
split), `packagedcode/alpine.py` (`stamp.partition('T')`, tier 2 split) and
`commoncode/filetype.py` (`utc_date[:10]`, tier 2 slice) — all four genuine
date-as-text handling. Precision looks high and recall low, and the
regression corpus alone yields nothing to classify, so the evidence step also
scans `site-packages` (Task 5 of the plan).

## Known limitations (accepted for this slice)

- No type information: `obj.isoformat()` on a non-date object is reported.
- Values passed between functions, stored on `self`, or returned are not
  followed.
- `sorted()`/`min()`/`max()` over lists of date strings are not detected.
- The site's hand-written "125 rules" counts (five pages) already disagree
  with the 130 registered rules; this slice does not touch them.
