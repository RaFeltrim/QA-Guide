# QA Guide — Quality Assurance Learning Resource

Open QA knowledge base with practical guides, checklists and testing
references, organized by career level (intern → senior) and available in
two language trees: [`en/`](en/) and [`pt-br/`](pt-br/).

> **Status (reviewed 2026-12-17):** documentation-only review. The content
> below reflects the repository structure as found on that date; no code in
> this repository was executed during the review. Last commit on `main`
> before this review: `cee37e4` (2026-05-12, "chore: add MIT license").
> There is currently no CI at the repository root — a link-check workflow
> is a known pending item (see "Known limitations").

## Start here / Comece aqui

| Step | English | Português (PT-BR) |
| --- | --- | --- |
| Entry guide | [`en/00_Guia_QA.md`](en/00_Guia_QA.md) | [`pt-br/00_Guia_do_QA.md`](pt-br/00_Guia_do_QA.md) |
| Language home | [`en/README.md`](en/README.md) | [`pt-br/README.md`](pt-br/README.md) |
| Consolidated guide | [`en/GUIA-QA.md`](en/GUIA-QA.md) | [`pt-br/GUIA-QA.md`](pt-br/GUIA-QA.md) |
| File index | [`en/99_Indice_de_Arquivos.md`](en/99_Indice_de_Arquivos.md) | [`pt-br/99_Indice_de_Arquivos.md`](pt-br/99_Indice_de_Arquivos.md) |
| Roadmap / changelog | [`en/ROADMAP.md`](en/ROADMAP.md) · [`en/CHANGELOG.md`](en/CHANGELOG.md) | [`pt-br/ROADMAP.md`](pt-br/ROADMAP.md) · [`pt-br/CHANGELOG.md`](pt-br/CHANGELOG.md) |
| References | [`en/REFERENCES.md`](en/REFERENCES.md) | [`pt-br/REFERENCES.md`](pt-br/REFERENCES.md) |
| Contributing | [`en/CONTRIBUIR.md`](en/CONTRIBUIR.md) | [`pt-br/CONTRIBUIR.md`](pt-br/CONTRIBUIR.md) |

Suggested reading order (from the entry guide): chapters
`capitulos/01_Fundamentos.md` → `02_Estagio.md` → `03_Junior.md` →
`04_Pleno.md` → `05_Senior.md`, in your language tree
([`en/capitulos/`](en/capitulos/) or [`pt-br/capitulos/`](pt-br/capitulos/)).

## Content index

Both language trees mirror the same structure:

| Folder | What it contains |
| --- | --- |
| `01-FUNDAMENTOS/` … `05-NIVEL-SENIOR/` | Original per-level material (fundamentals, intern, junior, mid-level/pleno, senior), kept for granularity |
| `capitulos/` | Consolidated chapters by level (01–05) |
| `STACK/` | Automation-tool notes: Cypress, Playwright, k6, Postman, Bruno, JMeter, Zephyr, GitHub Actions, BDD/Gherkin |
| `modelos/` | Template notes per tool (`jmeter.md`, `postman.md`, `zephyr.md`) |
| `gabarito/templates/` | Fill-in document templates (see below) |
| `exemplos/` | Examples for JMeter, Postman and Zephyr |
| `exercicios/` | Exercises by level (`estagiario.md`, `junior.md`, `pleno.md`, `senior.md`) |
| `docs/` | Extra docs, incl. an intern learning path |
| `posts/` | Editorial plan, style guide, calendar, backlog and post templates/drafts |
| `fixtures/` | Test fixtures |

Outside the language trees:

- [`gherkin-project/`](gherkin-project/) — a separate Gherkin/Cucumber
  project with its own [`README.md`](gherkin-project/README.md); read that
  file before using anything in it.
- [`index.html`](index.html) — redirects to this README.
- [`LICENSE`](LICENSE) — MIT.

## How to use the templates

1. **Document templates** — copy a file from `gabarito/templates/` in your
   language tree (e.g. [`pt-br/gabarito/templates/`](pt-br/gabarito/templates/))
   into your own project and fill in the placeholders:
   `test-plan.md`, `test-case.md`, `bug-report.md`, `qa-report.md`.
   [`modelos/README.md`](pt-br/modelos/README.md) explains that approved
   templates are meant to graduate from `gabarito/templates/` into
   `modelos/` over time.
2. **Tool templates** — [`modelos/`](pt-br/modelos/) has per-tool notes
   (JMeter, Postman, Zephyr); matching examples live in
   [`exemplos/`](pt-br/exemplos/).
3. **Integration templates** — `STACK/templates/` (e.g.
   [`pt-br/STACK/templates/`](pt-br/STACK/templates/)) contains example
   glue for Bruno/JMeter → Zephyr reporting, including
   `mapping-example.json` (test name → `zephyr_id`). Per the entry guide,
   the intended flow is: generate a JUnit/JSON report, run the conversion
   script with `--dry-run` first, validate the output, and only then run
   it for real after adjusting endpoints to your environment. These are
   examples to adapt — they were not executed or validated in the
   2026-12-17 review.
4. **Post templates** — editorial templates and drafts live under
   `posts/` in each language tree.

## Known limitations (2026-12-17)

- **Translation coverage is partial.** The `en/` and `pt-br/` trees mirror
  each other and several sections are still shared between them (same
  content in both trees, some file names in Portuguese). Entry documents
  exist in both languages; when an `en/` file is still in Portuguese,
  treat the `pt-br/` tree as the reference.
- **No CI yet.** There is no workflow at the repository root, so links are
  not checked automatically; adding a link-check CI is pending.
- Examples and integration scripts are reference material, not a tested
  product — validate them in your own environment before relying on them.

## Contributing

Contributions are welcome — see [`en/CONTRIBUIR.md`](en/CONTRIBUIR.md) /
[`pt-br/CONTRIBUIR.md`](pt-br/CONTRIBUIR.md).

## License

MIT — see [`LICENSE`](LICENSE).
