# Lab 09 Notes: SOLID Principles in Python

## Task 2: The Four Jobs `export_report` Originally Did

1. **Format selection and validation:** Inspecting `fmt` (`"csv"` vs `"json"`) and raising `ValueError(f"unknown format: {fmt}")` for unsupported formats.
2. **CSV serialization:** Building the `"id,name,percentage"` header and joining comma-separated student lines into a CSV string.
3. **JSON serialization:** Converting the `rows` list into pretty-printed JSON text via `json.dumps(rows, indent=2)`.
4. **File I/O persistence:** Opening `path` on disk with UTF-8 encoding and writing the rendered text to the file.

---

## Task 6(a): SOLID Principle Used in Tasks 2 to 5

| Task | SOLID Principle | How It Was Applied |
| :--- | :--- | :--- |
| **Task 2** | **Single Responsibility (S)** | Split CSV formatting (`to_csv`) and JSON formatting (`to_json`) out of `export_report`, giving each function one clear job and one reason to change. |
| **Task 3** | **Open/Closed (O)** | Replaced the `if/elif` dispatch chain with the `FORMATTERS` dictionary and `render(rows, fmt)` lookup so new formats can be registered without editing existing dispatch logic. |
| **Task 4** | **Open/Closed (O)** *(demonstrated)* | Added the `"text"` format by inserting `to_text(rows)` and one dictionary entry (`"text": to_text`) — `git diff --stat export.py` confirmed 7 insertions and 0 deletions. |
| **Task 5** | **Dependency Inversion (D)** | Extracted `write_file(path, text)` and injected `write: Writer = write_file` into `export_report`, allowing unit tests to supply an in-memory fake writer without touching the filesystem. |

---

## Task 6(b): Why We Did Not Create an Abstract `Formatter` Class Hierarchy

Python treats functions as first-class objects and relies on duck typing, so a plain function matching `(rows) -> str` already defines the formatter contract without an abstract base class. Creating an abstract `Formatter` class with one stateless subclass per format (`CsvFormatter`, `JsonFormatter`, `TextFormatter`) would add boilerplate, extra indirection, and single-method classes with no state — a classic sign of over-engineering. Stopping at a dictionary of functions achieves the exact same Open/Closed flexibility with minimal, readable code.


---

# Lab 10 notes

## Task 4: Bisect Result (`attendance.py`)
- **First bad commit:** `42af56b8ea14f084932c734eeac0065ca9c74164` (`42af56b`) — `Tidy can_sit_exam`
- **Bug introduced:** Changed `percent >= MINIMUM` to `percent > MINIMUM`, rejecting a student with exactly `75`% attendance.

## Task 6: Questions & Answers

### (a) How is `merge` different from `rebase`?
Both combine work from two branches, but `merge` keeps the original commit history of both lines intact and creates a new merge commit (resulting in a branching graph), whereas `rebase` replays your branch's commits one by one on top of the latest target branch so the history becomes a clean straight line with new commit hashes.

### (b) Why must you not rebase pushed commits?
Rebasing rewrites commit history by creating brand-new commit objects with new hashes and discarding the old ones. If those commits were already pushed and pulled by teammates, their local history will diverge from the rewritten remote branch, causing duplicate commits, painful merge conflicts, and history mismatches.

### (c) Why did the given test of `ranking.py` pass although the code had problems?
`test_normal_class` only checked the happy path: two students with positive scores (`84.0` and `40.0`), a non-empty class, and a single call to `honour_list("Ayesha")`. It never tested edge cases like a `0.0` top score (Rule 1), an empty `{}` dictionary (Rule 2), or calling `honour_list` a second time without a list (Rule 3), demonstrating that passing tests only prove the tested cases work.


---

# Lab 11 notes

## Task 1: Environment & Unpinned Package Version
- **Python version:** `Python 3.12.10`
- **Installed pytest version:** `pytest 9.2.0`
- **Why a classmate installing `pytest` next month could get a different version:** Running `pip install pytest` without a version pin always resolves and downloads the latest release published on PyPI at install time, so a future release (e.g., `9.3.0` or `10.0.0`) or updated transitive dependencies could change behavior between machines.

## Task 3: Locked Dependencies (`requirements.txt`)
- **Packages asked for in `[project.optional-dependencies].dev`:** `pytest`, `ruff`, `mypy`, `build` *(plus `hypothesis` required by `tests/test_properties.py`)*.
- **Two transitive packages in `requirements.txt` not asked for directly:** `pluggy==1.7.0` (pulled in by `pytest`) and `pyproject_hooks==1.3.3` (pulled in by `build`).

## Task 4: Rebuilding & Dependency Drift
When rebuilding `.venv` from `requirements.txt` and running `python lock.py`, `git diff requirements.txt` returned empty (exact match). After deliberately installing `pytest==8.0.0`, `python lock.py` detected the drift:

```diff
--- a/requirements.txt
+++ b/requirements.txt
@@ -11,7 +11,7 @@ pathspec==1.1.1
 pluggy==1.7.0
 Pygments==2.21.1
 pyproject_hooks==1.3.3
-pytest==9.2.0
+pytest==8.0.0
 ruff==0.17.8
 sortedcontainers==2.4.0
 typing_extensions==4.16.0
```

Restoring with `git checkout requirements.txt`, `python -m pip install -r requirements.txt`, and `python lock.py` returned `git diff requirements.txt` to empty.

## Task 5: Wheel Contents (`dist/gradebook_service-0.1.0-py3-none-any.whl`)
- **Files inside the wheel:** `attendance.py`, `errors.py`, `export.py`, `gradebook.py`, `models.py`, `ranking.py`, `report.py`, `result.py`, `rules.py`, and package metadata (`gradebook_service-0.1.0.dist-info/METADATA`, `WHEEL`, `top_level.txt`, `RECORD`).
- **Project files NOT in the wheel:** `tests/` (all test modules), `tools/`, `requests/`, `lock.py`, `requirements.txt`, `pyproject.toml`, `pytest.ini`, `.gitignore`, `.gitattributes`, `.coveragerc`, `NOTES.md`, `REVIEW.md`, `README.md`, `AI-USAGE.md`, and `.venv/`.
- Installing the wheel in isolated `..\wheel-test` and running `import result; print(result.letter(70))` printed `B`.

## Task 6: Questions & Answers

### (a) Range or pin — when do you use each?
- **Version ranges** (e.g., `pytest>=8`) are used in `pyproject.toml` to declare what compatible versions the project accepts when someone develops or installs it as a library.
- **Exact pins** (e.g., `pytest==9.2.0`) are used in the lockfile (`requirements.txt`) to freeze the exact version of every direct and transitive package so teammates and CI servers reproduce the identical environment every time.

### (b) Why is `requirements.txt` committed, while `.venv` is not?
`requirements.txt` is a tiny, cross-platform text file whose changes can be reviewed via `git diff`, whereas `.venv` contains thousands of megabytes of OS-specific binaries and compiled packages that break across Windows/Linux/macOS and can always be rebuilt deterministically from `requirements.txt`.

### (c) Why test the setup steps on a fresh copy?
Testing on a fresh `git clone` outside your working directory catches hidden local-only dependencies (uncommitted files, global packages installed outside `.venv`, OS-specific assumptions, or editable path leaks) before a teammate or CI runner hits them.


---

# Lab 12 notes

## Task 1: First CI Workflow
- Created branch `ci` and added `.github/workflows/ci.yml` running `python -m pytest` on `ubuntu-latest` (`Python 3.12`) after installing `requirements.txt` and `pip install -e . --no-deps`.
- Added `# Lab 12` section to `AI-USAGE.md`.
- **Observed GitHub Actions Run:** Workflow `CI` — `Task 1: Add initial GitHub Actions CI workflow and Lab 12 AI-USAGE.md` (Run `#52486470629`, commit `3f2f7e1`), status `success`; job `checks` ran for **24s** (`08:58:48Z` to `08:59:12Z`; total workflow run **33s**).

## Task 2 & Task 3: Quality Gates and Red Build (`bad` branch)
- Added `ruff check .` and `mypy lock.py result.py attendance.py ranking.py export.py gradebook.py models.py rules.py errors.py report.py tests` after `python -m pytest`.
- On branch `bad`, adding unused `import os` to `result.py` caused `ruff check .` to fail with:
  ```text
  F401 [*] `os` imported but unused
   --> result.py:1:8
  ```
- **Why the job turns red even though earlier steps pass:** `actions/checkout@v4`, `actions/setup-python@v5`, `pip install -r requirements.txt`, `pip install -e . --no-deps`, and `python -m pytest` (74 passed) all succeed, but GitHub Actions stops at the first non-zero exit code (`ruff check .` exits with `1`), marking the entire job red and skipping `mypy`.
- Removed the unused `import os` on `bad` (`0b824fa`, Run `#52487244033`), turning all checks green again (`success` after intentional red Run `#52486624571` on `e99ea58` where `pytest` succeeded, `ruff check .` failed, and `mypy` was skipped).

## Task 4 & Task 5: Matrix, Caching (`cache: pip`) & CI Badge
- Added `strategy.matrix` for Python `["3.11", "3.12", "3.13"]` (`1bfb6cf`, Run `#52487248140`); all three jobs (`checks (3.11)`, `checks (3.12)`, `checks (3.13)`) finished `success`.
- Added `cache: pip` under `actions/setup-python@v5` and added the CI badge (`![CI](...)`) to `README.md` (`8bccd60`), followed by an empty commit (`Run CI again`, `69023aa`).
- **Measured `python -m pip install -r requirements.txt` step durations:**
  - **First run (`8bccd60`, Run `#52487414654`, 35s total):** `9s` on Python `3.11`, `7s` on Python `3.12`, `7s` on Python `3.13`.
  - **Second cached run (`69023aa`, Run `#52487599754`, 28s total):** `4s` on Python `3.11`, `5s` on Python `3.12`, `7s` on Python `3.13`.

## Task 6: Questions & Answers

### (a) What is a quality gate?
A quality gate is an automated check (such as `pytest`, `ruff check .`, or `mypy`) that every code change must pass before it can be merged. If any gate fails (exits non-zero), the CI status turns red and blocks the merge.

### (b) What can a matrix find that one Python version cannot?
A matrix runs the same tests and checks across multiple Python versions (here `3.11`, `3.12`, and `3.13`), catching version-specific syntax errors, deprecated or newly added stdlib APIs (e.g., `datetime.UTC` introduced in 3.11), and behavioral or wheel/dependency incompatibilities that only surface on another interpreter version.

### (c) Why protect `main`?
Protecting `main` enforces that nobody (not even administrators) can push directly to `main` or merge a pull request with failing checks or missing reviews, guaranteeing that `main` stays deployable and passing at all times.
