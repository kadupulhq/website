# Kadupul website

[![Quality gate](https://sonarcloud.io/api/project_badges/measure?project=kadupulhq_website&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=kadupulhq_website)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/kadupulhq/website/badge)](https://scorecard.dev/viewer/?uri=github.com/kadupulhq/website)

[Documentation website](https://kadupulhq.github.io/website/) for [Kadupul](https://github.com/kadupulhq/kadupul), built with
[Astro](https://astro.build) and [Starlight](https://starlight.astro.build).

![The home page of the Kadupul documentation site](docs/images/home.png)

The English home page of the built site, in the light theme.

## Check application changes

Use the [application guides](https://github.com/kadupulhq/kadupul/tree/main/docs)
and the code on the target branch when editing `src/content/docs/`. Check the
PHP floor and extensions in `composer.json` and list current commands with
`php bin/console list kadupul` in a built application checkout.
The [validation notes](CONTENT_VALIDATION.md) identify the revisions checked.
Keep `1.2.31/` as an archive. Follow the [translation workflow](TRANSLATING.md)
when a change affects localized pages.

## Develop

```bash
npm ci
npm run dev      # local server with hot reload
npm run build    # static output in dist/
npm run preview  # serve the built output
```

The site deploys to GitHub Pages on pushes to `main`. The `/website/` base path
is configured in `src/site.mjs`; Markdown links are prefixed during rendering.
The link and locale checkers keep this base when given alternate directories.
Use `--base /` explicitly to validate a build served at a domain root.

Node 22.23.4 or newer. The pinned version is in `.node-version`.

Run `npm run check:all` before submitting changes. This runs type checks, prose
checks, the static build, regression tests with coverage, and internal link and
locale validation. CI and deployment use the same command.

`npm run test:coverage` requires a current `dist/` build and enforces 100% lines,
statements, branches, and functions for every application and validation-script
file. Untouched files count toward coverage. Tests render the custom Astro footer
in all 22 locales; the full build also exercises framework integrations. HTML and
LCOV reports are written to `coverage/` and uploaded by CI. A separate CI job sends
that LCOV report to SonarQube Cloud with a token that it requests for the scan and
that expires after 30 minutes. CI uses no stored token. An organization
administrator must turn on
**Administration > Organization settings > Analysis > Enable secretless analysis
for GitHub Actions**, and automatic analysis must be off.
Coverage measures executed code, not translation quality or completeness.

Dependabot builds skip the Sonar analysis. After approving the exact current
revision, a maintainer can run `sonar-reviewed-bot.yml` from `main`, passing the
pull request number and full head SHA:

```bash
gh workflow run sonar-reviewed-bot.yml --ref main \
  -f pr_number=PR_NUMBER -f head_sha=FULL_HEAD_SHA
```

The workflow requires an open same-repository Dependabot PR, approval from a
dispatching maintainer for that SHA, and successful PR CI with its coverage artifact. It runs
the scanner with configuration from `main`, without executing PR scripts, and
publishes the real Sonar quality gate for the reviewed revision. A new commit
requires another approval and analysis. Check the PR's required Sonar result
before merging.

## Languages

See [the translation workflow](TRANSLATING.md) for site catalogs, per-string
review tracking and the pending Weblate setup.

English keeps its existing URLs. The site offers 22 locale options:

| Language | URL prefix | Language tag |
|---|---|---|
| English | `/` | `en` |
| Simplified Chinese | `/zh-cn/` | `zh-CN` |
| Hindi | `/hi/` | `hi` |
| Spanish | `/es/` | `es` |
| Latin American Spanish | `/es-419/` | `es-419` |
| Modern Standard Arabic | `/ar/` | `ar` |
| French | `/fr/` | `fr` |
| Canadian French | `/fr-ca/` | `fr-CA` |
| German | `/de/` | `de` |
| Japanese | `/ja/` | `ja` |
| European Portuguese | `/pt-pt/` | `pt-PT` |
| Brazilian Portuguese | `/pt-br/` | `pt-BR` |
| Swahili | `/sw/` | `sw` |
| Hausa | `/ha/` | `ha` |
| Yoruba | `/yo/` | `yo` |
| Italian | `/it/` | `it` |
| Korean | `/ko/` | `ko` |
| Indonesian | `/id/` | `id` |
| Dutch | `/nl/` | `nl` |
| Polish | `/pl/` | `pl` |
| Bengali | `/bn/` | `bn` |
| Sinhala | `/si/` | `si` |

Arabic uses right-to-left layout. English fallback content retains its own
language and direction. Regional variants have separate wording: for example,
Portuguese `ficheiros`/`utilizadores` versus Brazilian `arquivos`/`usuários`.
Keep Japanese and Korean prose in a consistent polite register and preserve
Yoruba diacritics when editing.

Each additional locale includes a homepage, full introductory overview, project-status
summary, security-policy summary, error page and generated documentation map.
The summaries link to the complete English pages. The requirements reference is
translated in full in all 22 locales, including all ten sections of the
2026–2027 revision. Latin American Spanish uses neutral `es-419` wording;
Brazilian Portuguese uses `pt-BR`, separately from Portugal Portuguese.
Other untranslated pages, including archived documentation, use Starlight's
English fallback with a translated notice. Translations remain drafts awaiting
fluent-speaker review; the rest of the reference manual is not fully translated.

- Edit translated Markdown under `src/content/docs/<locale>/`, using the same
  paths as English pages. Keep command names, settings and filenames unchanged.
- Configure locales in `src/i18n/locales.mjs`, edit site labels in
  `translations/site/<locale>.json`, using lowercase locale keys such as `fr-ca`
  and `pt-br`. Run `npm run translations:build` after site-label changes.
  Edit interface/version notices in `src/content/i18n/<language>.json`, using the
  exact language tag above, including region capitalization (`fr-CA`, `pt-BR`).
  Numeric `es-419` has an explicit
  Spanish interface dictionary; the framework does not supply that fallback.
- `npm run build:map` generates the map for every locale, marking English-only
  entries. Do not edit generated maps by hand. `npm run check:maps` compares all
  checked-in maps without writing files and runs before the build in validation.
- `src/i18n/translations.json` records the English source SHA-256 for each summary
  or translation. When English changes, review and update the translation before
  updating its recorded hash. Keep `review: draft` until a fluent reviewer checks it.
- `npm run check:locales` checks built routes, switches, navigation, fallback,
  text direction, custom interface labels and translation source hashes. Stale project
  policy translations fail validation; other source drift produces warnings. Use `npm run check:locales --
  --strict-drift` to require synchronized translations. `npm run check:all` includes
  the standard checks.

The prose linter checks structure in every language and applies English editorial
rules only to English content. Project policies and error pages are excluded from
version snapshots in every locale; existing English archives are preserved.

## How the docs are organized

Pages follow [Diátaxis](https://diataxis.fr), which separates documentation by what
the reader is trying to do:

| Section | Answers |
|---|---|
| `start/` | "Teach me", read in order, once |
| `guides/` | "Help me do this specific thing" |
| `concepts/` | "Help me understand why" |
| `reference/` | "Tell me exactly", looked up, never read through |
| `project/` | Status, license, and scope of the Cacti compatibility goals |

Mixing these is the usual reason documentation feels unusable. A reference page that
explains its reasoning is slow to look things up in, and a tutorial that lists every
option is impossible to follow.

## Versioning

`main` is the live documentation and the only thing you edit. Archived versions
live in `src/content/docs/<slug>/`, are generated, and are frozen once cut. Fixing
something in an archived version means editing that version's own file on purpose,
not editing `main` and expecting it to flow backwards.

Pages under `project/` and the site-wide `404.md` page are excluded from
versioning. Project pages always serve the latest copy.

The snapshot is cut by the build. If you are part way through a large documentation
change, comment out the `starlightVersions` block first, or any `npm run build`
will freeze a half-written version. Delete the generated directory and rebuild if
that happens.

## Writing rules

- Every page states what it is for in its `description`. That text is the meta
  description and the search result, so write it for a stranger.
- Pages describing behavior that does not exist yet carry a `banner` or a `:::caution`
  saying so. Documenting unbuilt software as though it were shipped is how docs lose
  their credibility permanently.
- Verify claims against the target Kadupul source version. Check the license
  before adapting any third-party prose.

## License

| What | Licence | File |
|---|---|---|
| Documentation in `src/content/docs/` | CC BY-SA 4.0 | `LICENSE-docs` |
| Site code, config, styles, scripts | GPL-3.0-or-later | `LICENSE` |

CC BY-SA 4.0 is listed by Creative Commons as one-way compatible with GPLv3, so
documentation text can move into the GPL-licensed project tree. The reverse does
not hold.
