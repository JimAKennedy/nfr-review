# M001/S01 — Python date-string extraction and rule: implementation plan

**Slice:** M001/S01 — ledger `docs/plans/date-string-rule/ledger.md`

**Design:** `docs/plans/date-string-rule/M001-S01-design.md` (approved
2026-12-11). Read it first: it defines every term used below (producer,
operation, tier, scope). This slice is a **proof of concept** for the broader
implementation in M002–M005; Task 5's evidence is its main deliverable.

## Task status

- [ ] Task 1 — `PythonDateStringOp` payload model
- [ ] Task 2 — Tier 1 extraction: slice, split, compare, unpadded format
- [ ] Task 3 — Tier 2 extraction: same-scope variables
- [ ] Task 4 — `date-string-manipulation` rule, metadata, catalogue, snapshots
- [ ] Task 5 — False-positive evidence and slice close-out

## Definition of Done

- [ ] The python-ast payload carries `date_string_ops` for slicing, splitting and ordering comparison of a date-to-text call result (tier 1) and of a local variable assigned from one in the same scope (tier 2)
- [ ] Non-zero-padded `strftime`/`strptime` directives (`%-X`, `%#X`) are extracted as tier 1
- [ ] Rule `date-string-manipulation` reports each extracted operation as an amber finding, with confidence by tier, and a green all-clear when there are none
- [ ] The rule has metadata and appears in the regenerated `site/src/data/rules.json`
- [ ] Each outcome above, and each known non-match, is locked by a named test case
- [ ] Regression snapshots are refreshed in the same commit as the rule, and every new finding in them is classified true or false positive in the evidence file
- [ ] A self-scan of this repository and a scan of the project virtualenv's `site-packages` are classified the same way in the evidence file

## Validation

Tokens from `.jk/validations.yml`, run from the repository root with the
project venv active (`source .venv/bin/activate`, so `python` is
`.venv/bin/python`):

- `format` — `pre-commit run --all-files`
- `unit` — `python -m pytest -n auto -m "not regression" tests/`
- `regression` — `python -m pytest -n auto -m regression --timeout=600 tests/regression`
- `discipline` — `jk-standards ledger`
- `gate` — `pre-commit run --all-files && python -m pytest -n auto -m "not regression" tests/ && python -m pytest -n auto -m regression --timeout=600 tests/regression`

## Conventions for every task

- Work on branch `feat/date-string-rule-m001`, created from an up-to-date
  `main`: `git fetch origin && git switch -c feat/date-string-rule-m001 origin/main`.
  One branch for the whole milestone (project `CLAUDE.md`, "Branch
  Discipline").
- After editing any `.py` file run `ruff format <file>` on it before
  committing (project `CLAUDE.md`).
- Each task's commit also ticks that task's box under **Task status** above.
- Commit messages end with these trailers (then any attribution line your
  tooling adds):

  ```
  Plan: docs/plans/date-string-rule/ledger.md
  Slice: M001/S01
  Rows: <the task's rows>
  ```

- Tasks 1–3 add payload data that no rule reads yet, so findings and
  snapshots cannot change; they owe `unit` and `format`. Task 4 is the first
  task that changes findings and owes `regression`, with the snapshot refresh
  in the **same** commit.
- The python-ast collector version stays `0.2.0` (design, "Payload").

---

## Task 1 — `PythonDateStringOp` payload model

**Rows:** D1
**Consumes:** nothing. **Produces:** `PythonDateStringOp` and
`PythonAstFilePayload.date_string_ops`, used by Tasks 2–4.

**Files:**
- Modify `src/nfr_review/collectors/payloads/python_ast.py`
- Create `tests/test_python_date_string_ops.py`

### Steps

1. Create `tests/test_python_date_string_ops.py`:

   ```python
   # Copyright 2026 nfr-review contributors
   # SPDX-License-Identifier: Apache-2.0
   """Tests for date-string operation extraction in the python-ast collector."""

   from __future__ import annotations

   from pathlib import Path

   from nfr_review.collectors.payloads.python_ast import (
       PythonAstFilePayload,
       PythonDateStringOp,
   )
   from nfr_review.collectors.python_ast import PythonAstCollector


   def _ops(tmp_path: Path, code: str) -> list[tuple[str, int, str, str, str, int]]:
       """Parse *code* with the real collector; return its ops as sortable tuples."""
       (tmp_path / "mod.py").write_text(code)
       results = PythonAstCollector().collect(tmp_path, config=None)
       assert len(results) == 1
       return [
           (o["op"], o["tier"], o["source"], o["variable"], o["detail"], o["line"])
           for o in results[0].payload["date_string_ops"]
       ]


   class TestPayloadModel:
       def test_default_is_empty_list(self) -> None:
           payload = PythonAstFilePayload(
               file_path="a.py",
               module_path="a",
               classes=[],
               catch_blocks=[],
               log_statements=[],
               functions=[],
               imports=[],
               async_calls=[],
           )
           assert payload.date_string_ops == []

       def test_op_fields(self) -> None:
           op = PythonDateStringOp(
               op="slice", tier=1, source="isoformat", variable="", detail="", line=3
           )
           assert (op.op, op.tier, op.line) == ("slice", 1, 3)
   ```

   `_ops` is used from Task 2 onward; it is defined now so the file's shape
   is fixed.

2. Run `python -m pytest tests/test_python_date_string_ops.py -q` and watch
   it fail with `ImportError: cannot import name 'PythonDateStringOp'`.

3. In `src/nfr_review/collectors/payloads/python_ast.py`:
   - add `from pydantic import Field` below `from __future__ import annotations`;
   - add `"PythonDateStringOp",` to `__all__` (keep it alphabetical: after
     `"PythonClassInfo",`);
   - add this class directly above `class PythonAstFilePayload`:

     ```python
     class PythonDateStringOp(BasePayload):
         """A formatted date or time handled as text (design: M001-S01-design.md)."""

         op: str  # "slice" | "split" | "compare" | "unpadded-format"
         tier: int  # 1: direct call result; 2: via a same-scope local variable
         source: str  # producing call, or for unpadded-format the call taking the format
         variable: str  # tier 2 only: the local variable name; otherwise ""
         detail: str  # unpadded-format only: the directive, e.g. "%-H"; otherwise ""
         line: int  # 1-based
     ```

   - add as the last field of `PythonAstFilePayload`:

     ```python
         date_string_ops: list[PythonDateStringOp] = Field(default_factory=list)
     ```

4. In the module docstring of `src/nfr_review/collectors/python_ast.py`,
   append after the `async_calls` entry (before the closing `"""`):

   ```
       date_string_ops: list[dict] — each with:
           op: str — "slice", "split", "compare" or "unpadded-format"
           tier: int — 1 (direct date-to-text call) or 2 (same-scope variable)
           source: str — e.g. "isoformat", "str(datetime)", "strftime"
           variable: str — tier 2 variable name, else ""
           detail: str — unpadded directive such as "%-H", else ""
           line: int — 1-based
   ```

5. Run `python -m pytest tests/test_python_date_string_ops.py -q` → 2 passed.
   Run `ruff format` on the three files, then `unit`.

6. Tick Task 1 above, then commit:

   ```
   git add src/nfr_review/collectors/payloads/python_ast.py src/nfr_review/collectors/python_ast.py tests/test_python_date_string_ops.py docs/plans/date-string-rule/M001-S01-plan.md
   git commit -m "feat(python-ast): add date_string_ops payload model

   Plan: docs/plans/date-string-rule/ledger.md
   Slice: M001/S01
   Rows: D1"
   ```

**Check:** `unit` passes.

---

## Task 2 — Tier 1 extraction: slice, split, compare, unpadded format

**Rows:** D2
**Consumes:** `PythonDateStringOp` (Task 1), `_ops` test helper (Task 1).
**Produces:** `_extract_date_string_ops(root, source)` wired into
`PythonAstCollector._parse_file`, and the helpers `_producer_source`,
`_scope_of` and `_classify_operand` that Task 3 extends.

**Files:**
- Modify `src/nfr_review/collectors/python_ast.py`
- Modify `tests/test_python_date_string_ops.py`

### Steps

1. Append to `tests/test_python_date_string_ops.py`:

   ```python
   class TestTier1:
       def test_slice_of_isoformat(self, tmp_path: Path) -> None:
           assert _ops(tmp_path, "d = dt.isoformat()[:10]\n") == [
               ("slice", 1, "isoformat", "", "", 1)
           ]

       def test_slice_through_parentheses(self, tmp_path: Path) -> None:
           assert _ops(tmp_path, "d = (dt.isoformat())[0:10]\n") == [
               ("slice", 1, "isoformat", "", "", 1)
           ]

       def test_split_of_strftime(self, tmp_path: Path) -> None:
           code = 'h = now.strftime("%H:%M").split(":")[0]\n'
           assert _ops(tmp_path, code) == [("split", 1, "strftime", "", "", 1)]

       def test_partition_of_isoformat(self, tmp_path: Path) -> None:
           code = 'd, _, _ = dt.isoformat().partition("T")\n'
           assert _ops(tmp_path, code) == [("split", 1, "isoformat", "", "", 1)]

       def test_ordering_compare(self, tmp_path: Path) -> None:
           code = "if a.isoformat() < b:\n    pass\n"
           assert _ops(tmp_path, code) == [("compare", 1, "isoformat", "", "", 1)]

       def test_str_of_datetime_now(self, tmp_path: Path) -> None:
           code = "d = str(datetime.now())[:10]\n"
           assert _ops(tmp_path, code) == [("slice", 1, "str(datetime)", "", "", 1)]

       def test_unpadded_strftime(self, tmp_path: Path) -> None:
           code = 'x = dt.strftime("%-H:%M")\n'
           assert _ops(tmp_path, code) == [("unpadded-format", 1, "strftime", "", "%-H", 1)]

       def test_unpadded_strptime_windows_flag(self, tmp_path: Path) -> None:
           code = 'datetime.strptime(s, "%#d/%m")\n'
           assert _ops(tmp_path, code) == [("unpadded-format", 1, "strptime", "", "%#d", 1)]


   class TestTier1NonMatches:
       def test_equality_is_not_reported(self, tmp_path: Path) -> None:
           assert _ops(tmp_path, "if dt.isoformat() == other:\n    pass\n") == []

       def test_single_index_is_not_a_slice(self, tmp_path: Path) -> None:
           assert _ops(tmp_path, "c = dt.isoformat()[0]\n") == []

       def test_plain_strings_are_not_reported(self, tmp_path: Path) -> None:
           assert _ops(tmp_path, 'x = name[:10]\ny = line.split(",")\n') == []

       def test_padded_format_is_not_reported(self, tmp_path: Path) -> None:
           assert _ops(tmp_path, 'x = dt.strftime("%H:%M")\n') == []

       def test_slice_inside_compare_counts_once(self, tmp_path: Path) -> None:
           code = "ok = dt.isoformat()[:10] < cutoff\n"
           assert _ops(tmp_path, code) == [("slice", 1, "isoformat", "", "", 1)]
   ```

2. Run `python -m pytest tests/test_python_date_string_ops.py -q` and watch
   the `TestTier1` cases fail with `AssertionError: assert [] == [...]`: the
   collector does not populate the field yet, so every file gets the
   payload's default empty list. `TestTier1NonMatches` passes already; it
   must keep passing.

3. In `src/nfr_review/collectors/python_ast.py`:
   - add `import re` below `import logging`;
   - add `PythonDateStringOp,` to the import from
     `nfr_review.collectors.payloads.python_ast` (after `PythonClassInfo,`);
   - insert the following block directly after `_extract_async_calls`:

   ```python
   # --- Date-to-text handling (docs/plans/date-string-rule/M001-S01-design.md) ---

   _DATE_TEXT_METHODS = frozenset({"isoformat", "strftime", "ctime", "asctime"})
   _DATETIME_CONSTRUCTORS = frozenset(
       {"now", "utcnow", "today", "fromtimestamp", "utcfromtimestamp", "fromisoformat"}
   )
   _SPLIT_METHODS = frozenset({"split", "rsplit", "partition", "rpartition"})
   _ORDERING_OPERATORS = frozenset({"<", "<=", ">", ">="})
   _FORMAT_CALLS = frozenset({"strftime", "strptime"})
   _UNPADDED_DIRECTIVE = re.compile(r"%[-#][A-Za-z]")
   _SCOPE_TYPES = frozenset({"function_definition", "module"})


   def _unwrap_parens(node: Node | None) -> Node | None:
       """Strip redundant parentheses: ``((x))`` -> ``x``."""
       while node is not None and node.type == "parenthesized_expression":
           inner = [c for c in node.named_children if c.type != "comment"]
           if len(inner) != 1:
               return node
           node = inner[0]
       return node


   def _attr_name(node: Node | None, source: bytes) -> str:
       """Final name of an ``attribute`` node (``a.b.c`` -> ``c``), else ``""``."""
       if node is None or node.type != "attribute":
           return ""
       attr = node.child_by_field_name("attribute")
       return text(attr, source) if attr is not None else ""


   def _producer_source(node: Node | None, source: bytes) -> str:
       """Name the date-to-text call that *node* is, or ``""`` if it is not one."""
       node = _unwrap_parens(node)
       if node is None or node.type != "call":
           return ""
       func = node.child_by_field_name("function")
       name = _attr_name(func, source)
       if name in _DATE_TEXT_METHODS:
           return name
       if func is not None and func.type == "identifier" and text(func, source) == "str":
           args = node.child_by_field_name("arguments")
           named = [c for c in args.named_children if c.type != "comment"] if args else []
           if len(named) == 1:
               inner = _unwrap_parens(named[0])
               if inner is not None and inner.type == "call":
                   inner_func = inner.child_by_field_name("function")
                   if _attr_name(inner_func, source) in _DATETIME_CONSTRUCTORS:
                       return "str(datetime)"
       return ""


   def _scope_of(node: Node) -> Node | None:
       """Nearest enclosing ``function_definition`` or ``module``."""
       cur = node.parent
       while cur is not None and cur.type not in _SCOPE_TYPES:
           cur = cur.parent
       return cur


   def _scope_key(node: Node) -> int:
       scope = _scope_of(node)
       return scope.start_byte if scope is not None else -1


   def _classify_operand(
       operand: Node | None,
       source: bytes,
       bindings: dict[tuple[int, str], str],
   ) -> tuple[int, str, str] | None:
       """Return ``(tier, source, variable)`` when *operand* is date text, else None."""
       operand = _unwrap_parens(operand)
       if operand is None:
           return None
       producer = _producer_source(operand, source)
       if producer:
           return 1, producer, ""
       if operand.type == "identifier":
           key = (_scope_key(operand), text(operand, source))
           if key in bindings:
               return 2, bindings[key], key[1]
       return None


   def _producer_bindings(root: Node, source: bytes) -> dict[tuple[int, str], str]:
       """Same-scope variables bound only to producers (tier 2). Empty until Task 3."""
       return {}


   def _extract_date_string_ops(root: Node, source: bytes) -> list[PythonDateStringOp]:
       bindings = _producer_bindings(root, source)
       ops: list[PythonDateStringOp] = []

       def add(op: str, node: Node, hit: tuple[int, str, str], detail: str = "") -> None:
           tier, producer, variable = hit
           ops.append(
               PythonDateStringOp(
                   op=op,
                   tier=tier,
                   source=producer,
                   variable=variable,
                   detail=detail,
                   line=node.start_point[0] + 1,
               )
           )

       for node in find_nodes(root, "subscript"):
           if any(c.type == "slice" for c in node.children_by_field_name("subscript")):
               hit = _classify_operand(node.child_by_field_name("value"), source, bindings)
               if hit:
                   add("slice", node, hit)

       for node in find_nodes(root, "call"):
           func = node.child_by_field_name("function")
           name = _attr_name(func, source)
           if name in _SPLIT_METHODS and func is not None:
               hit = _classify_operand(func.child_by_field_name("object"), source, bindings)
               if hit:
                   add("split", node, hit)
           call_name = name
           if not call_name and func is not None and func.type == "identifier":
               call_name = text(func, source)
           if call_name in _FORMAT_CALLS:
               args = node.child_by_field_name("arguments")
               for arg in args.named_children if args is not None else []:
                   if arg.type != "string":
                       continue
                   match = _UNPADDED_DIRECTIVE.search(text(arg, source))
                   if match:
                       add("unpadded-format", node, (1, call_name, ""), match.group(0))
                       break

       for node in find_nodes(root, "comparison_operator"):
           if not any(c.type in _ORDERING_OPERATORS for c in node.children):
               continue
           for operand in node.named_children:
               hit = _classify_operand(operand, source, bindings)
               if hit:
                   add("compare", node, hit)
                   break

       return sorted(ops, key=lambda o: (o.line, o.op))
   ```

   - in `PythonAstCollector._parse_file`, add as the last argument of
     `PythonAstFilePayload(...)`:

     ```text
                 date_string_ops=_extract_date_string_ops(root, source),
     ```

4. Run `python -m pytest tests/test_python_date_string_ops.py -q` → all
   pass. Run `python -m pytest tests/test_python_ast_collector.py -q` → still
   passes (existing payload keys unchanged).

5. `ruff format src/nfr_review/collectors/python_ast.py tests/test_python_date_string_ops.py`,
   then `unit` and `format`.

6. Tick Task 2, then commit:

   ```
   git add src/nfr_review/collectors/python_ast.py tests/test_python_date_string_ops.py docs/plans/date-string-rule/M001-S01-plan.md
   git commit -m "feat(python-ast): extract tier 1 date-string operations

   Plan: docs/plans/date-string-rule/ledger.md
   Slice: M001/S01
   Rows: D2"
   ```

**Check:** `unit` and `format` pass.

---

## Task 3 — Tier 2 extraction: same-scope variables

**Rows:** D3
**Consumes:** `_producer_bindings` stub, `_scope_key`, `_producer_source`
(Task 2). **Produces:** a real `_producer_bindings`; tier 2 operations.

**Files:**
- Modify `src/nfr_review/collectors/python_ast.py`
- Modify `tests/test_python_date_string_ops.py`

### Steps

1. Append to `tests/test_python_date_string_ops.py`:

   ```python
   class TestTier2:
       def test_slice_of_local_variable(self, tmp_path: Path) -> None:
           code = "def f(dt):\n    s = dt.isoformat()\n    return s[:10]\n"
           assert _ops(tmp_path, code) == [("slice", 2, "isoformat", "s", "", 3)]

       def test_compare_of_local_variable(self, tmp_path: Path) -> None:
           code = "def f(a, b):\n    x = a.isoformat()\n    return x >= b\n"
           assert _ops(tmp_path, code) == [("compare", 2, "isoformat", "x", "", 3)]

       def test_split_of_module_variable(self, tmp_path: Path) -> None:
           code = 'stamp = now.strftime("%Y-%m-%d %H:%M")\nparts = stamp.split(" ")\n'
           assert _ops(tmp_path, code) == [("split", 2, "strftime", "stamp", "", 2)]


   class TestTier2NonMatches:
       def test_rebound_to_non_producer(self, tmp_path: Path) -> None:
           code = 'def f(dt):\n    s = dt.isoformat()\n    s = "abc"\n    return s[:2]\n'
           assert _ops(tmp_path, code) == []

       def test_rebound_by_for_loop(self, tmp_path: Path) -> None:
           code = (
               "def f(dt, xs):\n    s = dt.isoformat()\n"
               "    for s in xs:\n        pass\n    return s[:3]\n"
           )
           assert _ops(tmp_path, code) == []

       def test_rebound_by_augmented_assignment(self, tmp_path: Path) -> None:
           code = 'def f(dt):\n    s = dt.isoformat()\n    s += "Z"\n    return s[:3]\n'
           assert _ops(tmp_path, code) == []

       def test_outer_scope_not_followed(self, tmp_path: Path) -> None:
           code = "s = dt.isoformat()\ndef f(s):\n    return s[:2]\n"
           assert _ops(tmp_path, code) == []
   ```

2. Run `python -m pytest tests/test_python_date_string_ops.py -q` and watch
   the three `TestTier2` cases fail (the stub returns no bindings, so `_ops`
   returns `[]`). `TestTier2NonMatches` passes already and must keep passing.

3. In `src/nfr_review/collectors/python_ast.py`, replace the stub
   `_producer_bindings` with:

   ```python
   def _producer_bindings(root: Node, source: bytes) -> dict[tuple[int, str], str]:
       """Map ``(scope, name)`` to its producer for names bound only to producers.

       A name qualifies when at least one plain ``name = <producer>`` assignment
       binds it in a scope and no other assignment, augmented assignment or
       ``for`` target binds it in that scope. Rebinding disqualifies the name
       outright: no flow analysis (design, "Tier 2").
       """
       first: dict[tuple[int, str], str] = {}
       disqualified: set[tuple[int, str]] = set()
       for kind in ("assignment", "augmented_assignment", "for_statement"):
           for node in find_nodes(root, kind):
               left = node.child_by_field_name("left")
               if left is None or left.type != "identifier":
                   continue
               key = (_scope_key(node), text(left, source))
               producer = ""
               if kind == "assignment":
                   producer = _producer_source(node.child_by_field_name("right"), source)
               if producer:
                   first.setdefault(key, producer)
               else:
                   disqualified.add(key)
       return {k: v for k, v in first.items() if k not in disqualified}
   ```

4. Run `python -m pytest tests/test_python_date_string_ops.py -q` → all
   pass.

5. `ruff format` both files, then `unit` and `format`.

6. Tick Task 3, then commit:

   ```
   git add src/nfr_review/collectors/python_ast.py tests/test_python_date_string_ops.py docs/plans/date-string-rule/M001-S01-plan.md
   git commit -m "feat(python-ast): extract tier 2 date-string operations via same-scope variables

   Plan: docs/plans/date-string-rule/ledger.md
   Slice: M001/S01
   Rows: D3"
   ```

**Check:** `unit` and `format` pass.

---

## Task 4 — `date-string-manipulation` rule, metadata, catalogue, snapshots

**Rows:** D4, D5 (snapshot refresh only; classification is Task 5)
**Consumes:** `date_string_ops` populated by Tasks 2–3. **Produces:** the
registered rule `date-string-manipulation`, its metadata, its `rules.json`
entry and refreshed snapshots, which Task 5 classifies.

**Files:**
- Create `src/nfr_review/rules/date_string_manipulation.py`
- Modify `src/nfr_review/rule_metadata.py`
- Modify `site/src/data/rules.json` (regenerated, not hand-edited)
- Create `tests/test_date_string_rule.py`
- Modify `tests/regression/snapshots/*.jsonl` (regenerated)

### Steps

1. Create `tests/test_date_string_rule.py`:

   ```python
   # Copyright 2026 nfr-review contributors
   # SPDX-License-Identifier: Apache-2.0
   """Tests for the date-string-manipulation rule."""

   from __future__ import annotations

   from pathlib import Path

   from nfr_review.collectors.python_ast import PythonAstCollector
   from nfr_review.models import Evidence
   from nfr_review.registry import rule_registry
   from nfr_review.rule_metadata import get_metadata
   from nfr_review.rules.date_string_manipulation import DateStringManipulationRule


   def _evidence(ops: list[dict]) -> Evidence:
       return Evidence(
           collector_name="python-ast",
           collector_version="0.2.0",
           locator="app.py",
           kind="python-ast-file",
           payload={"file_path": "app.py", "date_string_ops": ops},
       )


   def _op(op: str, tier: int, **kw: object) -> dict:
       base = {
           "op": op,
           "tier": tier,
           "source": "isoformat",
           "variable": "",
           "detail": "",
           "line": 7,
       }
       return {**base, **kw}


   class TestDateStringRule:
       rule = DateStringManipulationRule()

       def test_registered_with_metadata(self) -> None:
           assert "date-string-manipulation" in rule_registry
           assert get_metadata("date-string-manipulation") is not None

       def test_tier1_slice_is_amber_085(self) -> None:
           result = self.rule.evaluate([_evidence([_op("slice", 1)])], None)
           (f,) = result.findings
           assert (f.rag, f.severity, f.confidence) == ("amber", "medium", 0.85)
           assert f.pattern_tag == "date-string-slice"
           assert f.evidence_locator == "app.py:7"
           assert f.summary == (
               "Formatted date handled as text: slicing the result of isoformat()"
           )

       def test_tier2_compare_names_variable(self) -> None:
           ev = _evidence([_op("compare", 2, variable="stamp")])
           (f,) = self.rule.evaluate([ev], None).findings
           assert f.confidence == 0.7
           assert f.pattern_tag == "date-string-compare"
           assert f.summary == (
               "Formatted date handled as text: string-comparing `stamp` (from isoformat())"
           )

       def test_str_datetime_source_not_double_parenthesised(self) -> None:
           ev = _evidence([_op("split", 1, source="str(datetime)")])
           (f,) = self.rule.evaluate([ev], None).findings
           assert f.summary.endswith("splitting the result of str(datetime)")

       def test_unpadded_format_is_low(self) -> None:
           ev = _evidence([_op("unpadded-format", 1, source="strftime", detail="%-H")])
           (f,) = self.rule.evaluate([ev], None).findings
           assert (f.rag, f.severity, f.confidence) == ("amber", "low", 0.9)
           assert f.summary == "Non-zero-padded date directive %-H in strftime()"

       def test_green_when_no_ops(self) -> None:
           (f,) = self.rule.evaluate([_evidence([])], None).findings
           assert f.rag == "green"

       def test_skipped_without_python_evidence(self) -> None:
           ev = Evidence(
               collector_name="java-ast",
               collector_version="0.1.0",
               locator="Main.java",
               kind="java-ast-file",
               payload={},
           )
           assert self.rule.evaluate([ev], None).skipped


   def test_end_to_end_with_real_collector(tmp_path: Path) -> None:
       (tmp_path / "job.py").write_text(
           "def run(dt):\n    day = dt.isoformat()[:10]\n    return day\n"
       )
       evidence = PythonAstCollector().collect(tmp_path, config=None)
       findings = DateStringManipulationRule().evaluate(evidence, None).findings
       assert [(f.rag, f.evidence_locator) for f in findings] == [("amber", "job.py:2")]
   ```

2. Run `python -m pytest tests/test_date_string_rule.py -q` and watch it
   fail with `ModuleNotFoundError: No module named 'nfr_review.rules.date_string_manipulation'`.

3. Create `src/nfr_review/rules/date_string_manipulation.py`:

   ```python
   # Copyright 2026 nfr-review contributors
   # SPDX-License-Identifier: Apache-2.0
   """Rule: date-string-manipulation — formatted dates handled as text.

   Reads ``date_string_ops`` from the python-ast payload. Proof of concept for a
   cross-language rule; see docs/plans/date-string-rule/.
   """

   from __future__ import annotations

   from collections.abc import Iterable

   from nfr_review.collectors.payloads.python_ast import (
       PythonAstFilePayload,
       PythonDateStringOp,
   )
   from nfr_review.models import Evidence
   from nfr_review.rules.framework import FieldRule, Hit

   _VERBS = {"slice": "slicing", "split": "splitting", "compare": "string-comparing"}
   _CONFIDENCE_BY_TIER = {1: 0.85, 2: 0.7}
   _UNPADDED_CONFIDENCE = 0.9
   _RECOMMENDATIONS = {
       "slice": (
           "Keep the value as a datetime and use its attributes (.date(), .hour) or"
           " parse with datetime.strptime/fromisoformat; never cut formatted text by"
           " position."
       ),
       "compare": (
           "Compare datetime objects, not their text; string order is only correct for"
           " zero-padded, same-timezone ISO 8601."
       ),
       "unpadded-format": (
           "Use zero-padded directives (%H, %d, %m); %- is glibc-only, %# is"
           " Windows-only, and variable-width output breaks later slicing and sorting."
       ),
   }
   _RECOMMENDATIONS["split"] = _RECOMMENDATIONS["slice"]


   def _call(source: str) -> str:
       return source if source.endswith(")") else f"{source}()"


   def _hit(op: PythonDateStringOp, file_path: str) -> Hit:
       locator = f"{file_path}:{op.line}"
       if op.op == "unpadded-format":
           return Hit(
               rag="amber",
               severity="low",
               confidence=_UNPADDED_CONFIDENCE,
               summary=f"Non-zero-padded date directive {op.detail} in {_call(op.source)}",
               recommendation=_RECOMMENDATIONS[op.op],
               locator=locator,
               pattern_tag="date-string-unpadded-format",
           )
       verb = _VERBS[op.op]
       if op.variable:
           what = f"{verb} `{op.variable}` (from {_call(op.source)})"
       else:
           what = f"{verb} the result of {_call(op.source)}"
       return Hit(
           rag="amber",
           severity="medium",
           confidence=_CONFIDENCE_BY_TIER[op.tier],
           summary=f"Formatted date handled as text: {what}",
           recommendation=_RECOMMENDATIONS[op.op],
           locator=locator,
           pattern_tag=f"date-string-{op.op}",
       )


   class DateStringManipulationRule(FieldRule[PythonAstFilePayload]):
       """Flag formatted dates that are sliced, split or compared as strings."""

       id = "date-string-manipulation"
       collector_name = "python-ast"
       evidence_kind = "python-ast-file"
       payload_type = PythonAstFilePayload
       pattern_tag = "date-string-manipulation"
       required_tech = ["python"]
       default_confidence = 0.85
       all_clear_summary = "No formatted dates handled as text detected."
       all_clear_recommendation = "No action required."

       def check(self, payload: PythonAstFilePayload, ev: Evidence) -> Iterable[Hit]:
           for op in payload.date_string_ops:
               yield _hit(op, payload.file_path)


   __all__ = ["DateStringManipulationRule"]
   ```

4. In `src/nfr_review/rule_metadata.py`, inside `RULE_METADATA`, directly
   above the `# --- Python rules ---` comment, add:

   ```python
       "date-string-manipulation": _m(
           "medium",
           "reliability",
           "Flags formatted dates and times that are sliced, split or compared as strings.",
           ["python", "datetime", "correctness"],
           ["ISO 25010:Reliability"],
       ),
   ```

5. Run `python -m pytest tests/test_date_string_rule.py tests/test_rule_metadata.py -q`
   → all pass.

6. Regenerate the catalogue and check the docs lint:

   ```
   python -m nfr_review.cli list-rules --format json > site/src/data/rules.json
   git diff --stat site/src/data/rules.json   # expect one entry added
   python scripts/lint_docs.py                # expect "All checks passed."
   ```

7. Run `regression`. It is expected to fail on snapshots of repositories
   with Python files. Refresh them and confirm:

   ```
   python -m pytest -n auto -m regression --timeout=600 tests/regression --update-snapshots
   python -m pytest -n auto -m regression --timeout=600 tests/regression
   git diff -U0 tests/regression/snapshots/ | grep '^[-+]{' | grep -v date-string-manipulation
   ```

   The last command must print nothing: every changed snapshot line belongs
   to the new rule. If it prints anything, stop — something else changed.
   (The pre-planning probe in the design found no amber operations in the
   corpus, so expect mainly one green all-clear line per repository with
   Python files.)

8. `ruff format` the new and changed `.py` files, then `unit` and `format`.

9. Tick Task 4, then commit everything in **one** commit:

   ```
   git add src/nfr_review/rules/date_string_manipulation.py src/nfr_review/rule_metadata.py site/src/data/rules.json tests/test_date_string_rule.py tests/regression/snapshots/ docs/plans/date-string-rule/M001-S01-plan.md
   git commit -m "feat(rules): add date-string-manipulation rule for Python

   Plan: docs/plans/date-string-rule/ledger.md
   Slice: M001/S01
   Rows: D4, D5"
   ```

**Check:** `regression` passes (and `unit`, `format`).

---

## Task 5 — False-positive evidence and slice close-out

**Rows:** D5 (classification)
**Consumes:** the rule and refreshed snapshots from Task 4. **Produces:**
`docs/plans/date-string-rule/evidence/M001-S01.md`, which decides how M002
proceeds.

**Files:**
- Create `docs/plans/date-string-rule/evidence/M001-S01.md`
- Modify `docs/plans/date-string-rule/ledger.md`
- Possibly modify `src/nfr_review/collectors/python_ast.py`,
  `tests/test_python_date_string_ops.py` and snapshots (step 5 only)

### Steps

1. **Regression corpus.** List the new non-green findings:

   ```
   git show HEAD -- tests/regression/snapshots/ | grep '^+{' | grep date-string-manipulation | grep -v '"rag": "green"'
   ```

2. **Self-scan** of this repository:

   ```
   nfr-review run --jsonl "$TMPDIR/self.jsonl" .
   python - "$TMPDIR/self.jsonl" <<'EOF'
   import json, sys
   for line in open(sys.argv[1]):
       rec = json.loads(line)
       if rec.get("rule_id") == "date-string-manipulation" and rec.get("rag") != "green":
           print(rec["evidence_locator"], "|", rec["summary"])
   EOF
   ```

3. **Wider corpus**: the project virtualenv's third-party packages. Record
   the `pip freeze | wc -l` count alongside the results so the run can be
   compared later.

   ```
   python - <<'EOF'
   import sysconfig
   from pathlib import Path
   from nfr_review.collectors.python_ast import PythonAstCollector
   from nfr_review.rules.date_string_manipulation import DateStringManipulationRule
   root = Path(sysconfig.get_paths()["purelib"])
   evidence = PythonAstCollector().collect(root, config=None)
   findings = DateStringManipulationRule().evaluate(evidence, None).findings
   print(len(evidence), "files")
   for f in findings:
       if f.rag != "green":
           print(f.evidence_locator, "|", f.pattern_tag, "|", f.confidence, "|", f.summary)
   EOF
   ```

   The design's probe found 4 operations here (`toml/encoder.py`,
   `scancode/outdated.py`, `packagedcode/alpine.py`,
   `commoncode/filetype.py`); if those packages are installed and any is
   missing from your output, treat it as a regression in Tasks 2–3 and
   investigate before continuing.

4. Write `docs/plans/date-string-rule/evidence/M001-S01.md` with:
   - the date, the commit scanned (`git rev-parse --short HEAD`), and the
     commands from steps 1–3;
   - one table per corpus with columns *Location*, *Op*, *Tier*, *Verdict*
     (`TP` or `FP`), *Reason* — read each reported line in its file before
     judging;
   - totals per corpus and per tier: files scanned, findings, TP, FP;
   - a **Recommendation for M002** paragraph: proceed as outlined, change the
     approach (and how), or stop — with the numbers that justify it.

5. For each false-positive *pattern* (not each instance), either:
   - add a `TestTier1NonMatches`/`TestTier2NonMatches` case reproducing it,
     fix the extraction, rerun steps 1–3 and update the evidence; any
     snapshot change from the fix is refreshed and committed with the fix; or
   - list it in the evidence file under **Known limitations** with the
     reason it is deferred to M003.

6. Close the slice in `docs/plans/date-string-rule/ledger.md`: tick every
   Definition of Done item for M001/S01, set rows D1–D5 to `done`, and set
   the slice `**Status:**` to `done`. Tick the same Definition of Done items
   in this plan, and tick Task 5.

7. Run `gate` and `discipline`; both must pass.

8. Commit:

   ```
   git add docs/plans/date-string-rule/ tests/ src/
   git commit -m "docs(plans): record M001/S01 false-positive evidence and close slice

   Plan: docs/plans/date-string-rule/ledger.md
   Slice: M001/S01
   Rows: D5"
   ```

9. Push `feat/date-string-rule-m001` and open a pull request whose
   description links the evidence file and states its recommendation for
   M002.

**Check:** `gate` and `discipline` pass; the evidence file has a verdict for
every non-green finding in all three corpora.
