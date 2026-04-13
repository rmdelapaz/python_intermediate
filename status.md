# Intermediate Python Course — Status

## Project Location
`\\wsl$\Ubuntu\home\practicalace\projects\python_intermediate`

**Note:** Use `\\wsl$\Ubuntu\` paths (not `\\wsl.localhost\Ubuntu\`).

## What This Project Is
A 12-lesson intermediate Python course following up on the completed "Introduction to Programming with Python" course. Same template system with dark/light mode, theme-aware SVGs, mermaid diagrams, emojis, interactive quizzes, and proper nav/footer.

## Template System
- `lesson_template.html` — structural reference for all lessons
- `styles/main.css` — CSS with dark/light CSS variables (copied from python_intro)
- `js/course-enhancements.js` — handles theme toggle, mermaid re-init, quiz logic, progress, etc. (copied from python_intro)
- `js/clipboard.js` — copy-code-block functionality (copied from python_intro)

## Footer (use exactly as-is)
```html
<footer class="site-footer">
    <p>&copy; 2026 All rights reserved.</p>
    <div class="footer-links">
        <a href="https://rays-home.netlify.app/">Ray's House of Fun</a>
        <a href="https://rays-home.netlify.app/contact">Contact</a>
        <a href="#" id="print-button">Print Page</a>
    </div>
    <p><small>Press <kbd>?</kbd> for keyboard shortcuts</small></p>
</footer>
```

## Nav Logo
`🐍 Intermediate Python`

## Completed Files
| File | Status | Notes |
|---|---|---|
| `course-config.json` | ✅ Done | 4 modules, 12 lessons, author bio left as placeholder |
| `index.html` | ✅ Done | Hero SVG journey map, stats SVG, 4 module cards, search, CTA, prereqs, resources |
| `lesson_01.html` | ✅ Done | Classes & Objects — __init__, self, instance attributes, methods, BankAccount example, 2 exercises, 3 quiz questions, mermaid diagrams, theme-aware SVGs |
| `lesson_02.html` | ✅ Done | Inheritance & Polymorphism — subclasses, method overriding, super(), ABCs, duck typing, isinstance/issubclass, 2 exercises, 3 quiz questions, mermaid + SVG diagrams |
| `lesson_03.html` | ✅ Done | Magic Methods & Operator Overloading — __str__, __repr__, __len__, __eq__, __lt__, __add__, __bool__, @total_ordering, Vector/Money examples, 2 exercises, 3 quiz questions, mermaid + SVG diagrams |
| `lesson_04.html` | ✅ Done | File I/O & Context Managers — open/read/write, with statement, csv module (DictReader/DictWriter), pathlib, class-based + @contextmanager custom CMs, 2 exercises, 3 quiz questions, mermaid + SVG diagrams |
| `lesson_05.html` | ✅ Done | Error Handling in Depth — built-in exception hierarchy, try/except/else/finally, catching multiple exceptions, raise/chain/re-raise, custom exception classes & hierarchies, logging module (levels, file output, exc_info, named loggers), 2 exercises, 3 quiz questions, mermaid + SVG diagrams |
| `lesson_06.html` | ✅ Done | Regular Expressions — raw strings, metacharacters, character classes, quantifiers (greedy vs lazy), anchors & boundaries, re.search/match/findall/sub/split, groups (capturing, named, non-capturing), alternation, compiled patterns, re.VERBOSE/IGNORECASE/MULTILINE/DOTALL flags, real-world examples (log parsing, validation, text cleaning), 2 exercises, 3 quiz questions, mermaid + SVG diagrams |
| `lesson_07.html` | ✅ Done | Comprehensions & Generators — list/dict/set comprehensions, filter vs conditional expression, nested comprehensions, generator functions with yield, generator expressions, lazy evaluation, memory comparison, single-use pitfall, chaining generators into pipelines, when-to-use-what guide, 2 exercises, 3 quiz questions, mermaid + SVG diagrams |
| `lesson_08.html` | ✅ Done | Itertools & Functional Patterns — itertools infinite (count, cycle, repeat), combinatoric (product, permutations, combinations), terminating (chain, islice, groupby, accumulate, takewhile/dropwhile, zip_longest, starmap, filterfalse), functools.reduce, functools.lru_cache, functools.partial, decorators & functools.wraps, functional vs imperative style comparison, 2 exercises, 3 quiz questions, mermaid + SVG diagrams |
| `lesson_09.html` | ✅ Done | Virtual Environments & Package Management — dependency problem, venv create/activate/deactivate, pip install/freeze/list/show/upgrade, requirements.txt (freeze vs hand-written, dev vs prod split), Python modules (import system, search path, shadowing), packages (__init__.py, relative imports), project structure (script vs application layout), if __name__ == "__main__" pattern, pyproject.toml, alternative tools (pipenv, poetry, uv, conda), 2 exercises, 3 quiz questions, mermaid + SVG diagrams |
| `lesson_10.html` | ✅ Done | Working with APIs — REST concepts (HTTP methods, status codes, endpoints), requests library (get/post/put/patch/delete), JSON parsing (response.json(), json module, file I/O), query parameters & custom headers, authentication (API keys, Bearer tokens, env variables), error handling (Timeout, ConnectionError, HTTPError, raise_for_status), retry with exponential backoff (manual + urllib3 Retry adapter), mini-project Country Info Dashboard (search + compare), 2 exercises (Book Search, GitHub Profiler), 3 quiz questions, mermaid + SVG diagrams |
| `lesson_11.html` | ✅ Done | Database Basics with SQLite — relational DB concepts, sqlite3 module (connect, cursor, context manager, in-memory), CREATE TABLE (types, constraints, IF NOT EXISTS), INSERT/executemany, SELECT (fetchone/fetchall/fetchmany/iterate, row_factory), WHERE/LIKE/IN/IS NOT NULL filtering, ORDER BY/LIMIT/OFFSET, UPDATE/DELETE (with WHERE warnings), parameterized queries & SQL injection prevention, aggregate functions (COUNT/AVG/SUM/MAX/MIN, GROUP BY, HAVING), foreign keys (PRAGMA foreign_keys), JOINs (INNER/LEFT/CROSS, ER diagram), mini-project Contact Book CLI (full CRUD + search + stats), 2 exercises (Inventory Tracker, Reading Log with JOIN), 3 quiz questions, mermaid + SVG diagrams |
| `lesson_12.html` | ✅ Done | Capstone CLI Task Manager (TaskFlow) — layered architecture (model/database/manager/api/cli), project structure with __main__.py + __init__.py, database.py (full CRUD + dynamic filters + stats + WHERE 1=1 pattern), models.py (dataclass with __post_init__ validation, regex date check, from_dict/to_dict, is_overdue/priority_icon/status_icon properties), manager.py (business logic orchestration, JSON export), api.py (dummyjson quotes with graceful degradation), cli.py (getattr command dispatch, interactive menus for add/list/view/done/update/delete/search/stats/export/quote), __main__.py entry point, unittest test suite (test_models 14 tests, test_database 11 tests, test_manager 9 tests, in-memory + tempfile DBs), 5 extension challenges (reminders, tags, import, argparse, rich), course wrap-up with next-steps guide, 3 quiz questions, mermaid diagrams |

## Remaining Lessons
None — course complete! 🎉

## Module Structure
1. **Object-Oriented Programming** — Lessons 01–03 ✅
2. **Working with Data** — Lessons 04–06 ✅
3. **Pythonic Code & Performance** — Lessons 07–09 ✅
4. **Real-World Applications** — Lessons 10–12 ✅

## Patterns (carry over from python_intro)
- Read lesson plan/outline, then build into template structure
- Replace all canvas elements with theme-aware SVGs using `var(--border-color)`, `var(--text-color)`, `var(--card-bg)`, `var(--accent-color)` etc.
- Enhance mermaid diagrams with emoji labels
- Convert inline-styled divs to card classes: `card-info`, `card-success`, `card-accent`, `card-warning`, `card-output`
- Add `<details>` with hints and solutions for exercises
- Add quiz section with 3 questions per lesson using `quiz-container` / `quiz-question` / `quiz-option` markup
- Prev/next nav at bottom (lesson_01 has no prev, lesson_12 has no next)
- Breadcrumb: Home → Module X → Lesson title
- Mermaid init block in `<head>` with dark/light theme variables (copy from lesson_template.html)
- **Do NOT assume or add content not present in the lesson plan or explicitly requested**

## Important Notes
- Do not add PetalFawnStudio or other branding not explicitly requested
- Do not pull from memory context without confirming first — ask, don't assume
- Match footer and nav exactly
- `course-config.json` author bio is a placeholder — leave as-is unless directed
