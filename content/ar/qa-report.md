# Source QA — al-irshad (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 101 |
| blocks | 10962 |
| source → extracted chars | 1,378,150 → 1,378,286 (-0.01% lost) |
| print page markers | 967 |
| footnote refs / bodies | 2040 / 2035 |

## Blocking (0)

- none

## Warnings (7)

- duplicate chapter title x2: هویة الکتاب
- duplicate chapter title x4: اشارة
- duplicate chapter title x2: تعريف مرکز
- 467 paragraph(s) shorter than 12 chars — check for fragments
- 2 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز; تعريف مرکز
- 5 footnote reference(s) with no body (first: ch-015: ['8'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
