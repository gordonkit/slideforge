# Changelog

All notable changes to this project will be documented in this file. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and Semantic Versioning.

## [Unreleased]

### Added

- A `cycle` layout family draws three to eight steps around a ring, each joined to the next by a
  curved arrow, with an optional `center` circle, for repeating processes such as a development life
  cycle. Steps are spaced along the ring by card size so the arrows stay clear of the cards.
- `table`, `cards`, `agenda`, and `process` slides accept `fillOpacity` (0–1) for patterned backgrounds. A table fills its
  header and every body row at that opacity, rows alternating light and dark; cards make their fill
  (or shape) translucent. Exported PowerPoint tables and shapes keep the transparency.
- A `cards/honeycomb` variant draws numbered hexagons in alternating columns that nest like a
  honeycomb, and a card's `blocks` can be left out to show only its title.
- A built-in `sapphire-sky` template: the navy and blue of `indigo-midnight`, slightly brighter
  (sky-blue accent on a sapphire navy in the dark theme).
- `table/lines` and `table/accent` variants: an open table with an accent-colored header over a thick
  rule, and an accent header with no column rules and an accent first column. PowerPoint keeps both.
- A `cycle/ring` variant draws the steps as segments of one ring, each nesting into the next with a
  triangular tip, with each step's description outside the ring.

### Fixed

- The `hub` lines no longer leave a notch where the first and last stubs meet the vertical line.
- Recognising an SVG image no longer takes exponential time on a file made of repeated XML comments.
- The documentation site is also available in Australian English (`/en-AU/`), matching
  gordonkit.com. It is the English text with a few Australian spellings, derived when the site
  is built, so there is no second copy of the content to keep in step.

### Changed

- The Japanese documentation pages now link to the Japanese edition of gordonkit.com.

## [0.7.0] - 2026-11-09

### Added

- Display-text objects accept optional `opacity` from 0 to 1. Browser rendering
  and editable PowerPoint text preserve the requested transparency, including
  fully transparent text and text outline / shadow effects.
- Templates accept `tokens.spacing["header-content"]` to configure the gap
  between slide headers and content. Omitted values retain the 24 CSS-pixel default.
- Documentation and all four site locales describe text opacity and header spacing.

### Fixed

- PPTX text-box width slack stays within the browser's clipping regions, avoiding
  text crossing panel boundaries.
- Standard native lists no longer duplicate left padding and hanging indentation;
  wrapped lines retain their alignment.
- Top-aligned native lists can use the available height before the next block or
  clipping boundary to accommodate Office font metrics.
- Adjusted text-box geometry uses integer EMU coordinates so PowerPoint can open
  the exported presentation reliably.

## [0.6.0] - 2026-11-08

### Fixed

- `panels/rows` with six or seven panels keeps the number, title, and content
  columns aligned across every row, including filled panels. Narrow-column
  padding now applies only to the default column variant.

### Added

- Tables and `SlideTable` / `DataTable` accept `columnAlignments` (`left`,
  `center`, or `right` per column) for headers and body cells, including PPTX export.
  Omitted values preserve left alignment.
- Panels accept optional slide-level `numbered`: `false` removes number labels and
  reclaims their space in both columns and rows. Omitted/`true` preserves numbered layouts.
- Gantt slides accept optional `barRadius` (0–120 CSS px) to override bar and track
  corners locally. Omitted values retain the template radius; explicit zero keeps
  square corners. Other layouts and progress behavior remain unchanged.
- All authored display-text fields accept strings or strict `{ text, fontSize? }` objects.
  Absolute CSS-pixel sizes and role/template-relative `{ delta }` adjustments preserve
  existing string rendering; resolved sizes are limited to 8–240px.
- Stats accept `labelDetail` for a separate smaller label line and boolean `highlight`
  for an accent fill with on-accent text in both variants and themes.
- Public `DisplayText`, `displayText`, `fontSizeSchema`, `textValue`, `DisplayTextContent`,
  and `TextTokens` support typed custom component use.
- Tables accept optional `columnWidths` percentages, one positive number per column summing to 100.
  `SlideTable` / `DataTable` render these through a `colgroup`; omitted widths retain equal columns.

## [0.5.0] - 2026-11-05

### Added

- Layouts: `media` (a picture with text), `stats` (key figures), `matrix` (2 × 2), `compare` (options side by side),
  `team` (people), `process` (steps joined by arrows), `hub` (a central idea), `code` (a listing), and `closing` (the
  last slide with contacts). `chart` gains the variants `columns` and `donut`.
- The layout gallery moved from `docs/components.md` to `docs/layouts.md` and one page per group of layouts.
- `panels` layout (`default` columns, `rows`): two to seven sections split by thin lines instead of cards. A
  panel can have a `color` that fills it, with a readable text color.
- `gradient` tokens (`card`, `panel`, 0–60): a top-to-bottom gradient on cards, agenda rows, and colored
  panels. Export draws it as a picture behind the editable text.

### Changed

- `process` steps and `hub` items are all the same size; every `hub` item is joined to the center circle by a line.
- Documentation site: layouts have their own menu group with one page per group of layouts, templates have their
  own page, the menu is grouped as Getting Started, Authoring, Layouts, Design, Reference, and Project, and every
  layout shows its JSON settings as a code block (also in `docs/layouts-*.md`).

## [0.4.0] - 2026-11-05

### Added

- `agenda` layout: two to eight numbered rows with a title and optional text. An item with `slide` links
  to that slide: a click in present mode jumps to it, and export writes PowerPoint "go to slide"
  buttons over the row. A `slide` that does not exist is rejected. `examples/basic` now has an agenda.
- `section` layout (`default`, `centered`, `band`): a chapter divider with an automatic number, for long
  presentations.
- `agenda` variants `chapters` (top level only, large numbers) and `outline` (chapters with linked
  subsections, from `items[].items`); `current` marks the chapter being opened; an agenda without `items`
  lists the `section` slides and links to them, so the links survive reordering.
- Slides have the id `slide-N`, and the presentation script accepts `#slide-N` as well as `#N`.
- Documentation of the optional slide `subtitle` as a one-line highlight under the title: what it is
  for, where it works, how long it can be, and how it exports.
- The `subtitle` is drawn as a highlight: accent colored, semibold, after a short accent bar (an editable
  rectangle in PowerPoint). Covers keep the muted tagline.
- `shadow` design tokens, off by default: `shadow.card` (0–60 px) puts a soft, blurred shadow under
  cards and hexagon and pentagon cards, and `shadow.text` (0–20 px) under slide, cover, and card
  titles. Export writes native PowerPoint shadows with a blur radius, including a text shadow on
  the editable run and a shadow on the hexagon and pentagon freeform shapes, which replace their
  SVG pictures.
- Export converts the first CSS `text-shadow` of any text to a PowerPoint text shadow.
- `cards/rounded`, `cards/badge`, `cards/circle`, `cards/hexagon`, and `cards/pentagon` variants:
  larger corners with an accent outline, a numbered accent circle above each centered card
  (`badge`), and accent-filled regular circles, hexagons, and pentagons that keep their
  proportions instead of stretching. Cards and circles export as native PowerPoint shapes; the
  polygons are editable freeform shapes.
- Eight built-in color templates, each with a light and a dark palette: `indigo-midnight`,
  `forest-emerald`, `ocean-violet`, `terracotta-graphite`, `sunset-orange`, `coffee-brown`,
  `crimson-red`, and `magenta-pink`. Light-theme accents keep at least about 4.5:1 contrast
  with the background. The documentation lists them with screenshots, and
  `npm run docs:template-screenshots` regenerates the images.
- `present <json> [--port 5181]` CLI command: serves the deck on loopback in presentation
  mode, with no reload client and no file watching, so a save never changes the screen
  mid-talk. API: `presentPresentation(input, port)` and `DEFAULT_PRESENT_PORT`.
- `build --present` and `RenderOptions.present`: write presentation mode into the HTML
  file, so it can be presented without SlideForge. Default `build` output is unchanged.
- Presentation mode: one slide at a time, scaled to fit the window; → ↓ PageDown Space
  and ← ↑ PageUp Shift+Space to move, Home/End, F for fullscreen. The slide number is kept
  in the URL hash, and slide changes are announced to screen readers.
- Speaker notes panel (N, closed with Esc) in `preview`, `present`, and `build --present`
  output: the current slide's `notes` as plain text. It is visible to the audience on a
  mirrored display.
- Presentation mode and the notes panel are inactive in automated browsers and when
  printing, so exporting a `--present` file or the `preview`/`present` URL gives the same
  PPTX as exporting the JSON.
- `build --embed-assets`: inline local and remote images as data URLs, so the HTML file
  shows its images offline. API: `embedImages(html, fetcher, baseUrl)`.
- `--block-private-network` for `build`, `preview`, `present`, and `export`, and the
  `SLIDEFORGE_BLOCK_PRIVATE_NETWORK=1` environment variable: refuse remote images on
  loopback, private, link-local, and other non-public addresses, including after
  redirects; during export, browser requests to them are refused too. The container
  image sets the variable. API: `ExportOptions.remoteImages.blockPrivateNetwork`.
- API: `RemoteImageFetcher`, `RemoteImageError`, `DEFAULT_REMOTE_IMAGE_OPTIONS`,
  `isPrivateAddress`, `ExportOptions.remoteImages`, and a `ServeOptions` argument for
  `previewPresentation` and `presentPresentation`.

### Changed

- Five cards: the lower two keep the width of the upper three and are centered, instead of
  stretching to fill the row.
- Remote (HTTP/HTTPS) images are downloaded by SlideForge in Node instead of being
  loaded by the browser, so the image host's CORS and `Cross-Origin-Resource-Policy`
  headers no longer matter. Limits: 25 MiB per image, 200 MiB per deck, 30 seconds per
  request, 5 redirects; no cookies or credentials are sent.
  - `export` inlines them into the export page.
  - `preview` serves them from memory under `/@slideforge/remote/` and lists images that
    fail, with their slide and cause, in a banner.
  - `present` downloads them all before starting and refuses to start if one fails;
    afterwards it needs no network for images.
- Image errors name the slide and the cause: a web page instead of an image (with hints
  for Google Drive, OneDrive/SharePoint, and Dropbox share links), an HTTP error, an
  unsupported or mismatched type, too large, a timeout, or too many redirects.

## [0.3.0] - 2026-10-29

### Added

- `timeline` layout family: 2–6 `events` (`date`, `title`, optional `text`) drawn left to
  right as markers on an accent rail, which export as editable text and shapes. New
  token `layout["timeline-marker"]` (36 px).
- `gantt` layout family, a project schedule: 2–12 `periods` and 1–8 `tasks` (`label`,
  one-based inclusive `start` and `end`, optional `progress` 0–100) drawn as bars on
  a shared grid, as editable text and shapes. New tokens `layout["gantt-label"]`
  (420 px) and `layout["gantt-row"]` (84 px).
- `blank` layout family: a slide that draws only its background, for full-bleed images
  and Math Background Studio designs. `subtitle` and `footer` are rejected; the title
  labels the slide but is not drawn.
- Documentation: code examples on the site are wrapped to avoid horizontal scrolling;
  a guide to using Math Background Studio (`bg.gordonkit.com`) share
  links as backgrounds (`docs/backgrounds.md` and the site), and a screenshot of each
  layout and variant, generated by `npm run docs:screenshots`.
- `example [name] [--output <directory>]` CLI command: lists the bundled examples, or
  copies one (`basic`, `variants`, `templates`) with its assets and template into an
  empty or new folder.
- GitHub Container Registry image: release tags also push the container image to
  `ghcr.io/gordonkit/slideforge`, with the same tags as Docker Hub.
- Documentation site: a static, `noindex` 404 page, so unknown paths return 404 instead
  of the overview, and an `og:image` social preview on every page.

### Changed

- `cards` arranges its grid by the number of cards: one spans the width, two sit side
  by side, four form a 2 × 2 grid, and five are three over two; three and six keep
  three columns. Previously one, two, four, and five cards left empty grid cells.
- `examples/basic` (and `init`) has a timeline, a gantt, and a blank slide.

## [0.2.0] - 2026-10-29

### Added

- Title outlines: the template token `border["title-outline"]` (0–4 px) strokes slide and
  cover titles in the new `outline` palette color. Export writes any CSS
  `-webkit-text-stroke` as a native PowerPoint text outline (`<a:ln>`) on the editable run,
  which the converter otherwise drops. LibreOffice does not draw these outlines.
- Docker Hub image: release tags also publish `gordonkit/slideforge` (`<version>`,
  `<major>.<minor>`, and `latest`, `linux/amd64`) with an SBOM attestation and build
  provenance. Before npm publishing, the release workflow checks the Docker Hub settings
  and exports and validates the bundled example in the container.

## [0.1.1] - 2026-10-26

The first release published through npm trusted publishing; the package's contents are
unchanged from 0.1.0.

### Changed

- The release workflow publishes only through trusted publishing (GitHub OIDC). The
  one-time `NPM_TOKEN` used for 0.1.0 is removed from the workflow and the repository.

## [0.1.0] - 2026-10-26

The first release, published to npm as `slideforge`.

### Added

- Phase 1 framework: strict JSON schema, 16:9 layouts with light and dark themes, React
  components, HTML rendering, loopback Vite preview, editable PPTX export through
  `dom-to-pptx`, layout and PPTX structure validation, optional LibreOffice visual comparison,
  and the `init`, `build`, `preview`, `export`, and `validate` CLI commands.
- The npm package `slideforge`: `npm install slideforge` provides the `slideforge` command
  and the library API, with the built-in templates and examples. A tag-triggered release
  workflow checks the version, runs the tests, installs the packed tarball in a clean project
  (`npm run test:package`), and publishes it with npm provenance.
- Documentation site at <https://slideforge.gordonkit.com/> in English, Traditional Chinese,
  Simplified Chinese, and Japanese, deployed to Cloudflare Pages from `main`.
- Open-source project files: code of conduct, security policy, support guide, changelog,
  Dependabot configuration, and translated READMEs.
- Layout names can state a variant: `"layout": "cover/default"`. The family before the
  slash decides the slide's fields and the variant only how it is drawn; a bare family name
  is drawn as `default`. Slides carry
  `sf-variant-<variant>` and `data-variant`, `backgrounds` accepts `family/variant` keys,
  which take precedence over the family's key, and an unknown variant names the family's
  valid ones. `layoutFamilies`, `layoutNames`, `layoutFamily`, `layoutVariant`, and
  `slideVariant` are exported. Layout families are defined in `src/layouts/<family>/` and
  listed in `src/layouts/registry.ts`.
- Cover variants `cover/centered`, `cover/split` (an accent panel on the right third), and
  `cover/band` (a full-bleed accent block behind the title), shown in `examples/variants`.
  `layoutTokens` gains `cover-panel: 640`.
- A `quote` layout family: a required `quote` (up to 1,000 characters) and an optional
  `attribution`, with `default` (beside an accent bar) and `centered` variants.
  `examples/basic` ends with a quote slide, so `init` now creates seven slides.
  `typographyTokens` gains `quote: 54` and `borderTokens` gains `accent: 6`.
- Templates: data that sets a presentation's look apart from its content. A template can
  override each theme's palette, the font family, numeric design tokens within bounds that
  keep the canvas geometry, backgrounds, and the variant each family's bare-name slides are
  drawn with. A presentation names one with `"template"`: a built-in name (`default`,
  `corporate`) or a `./`/`../` path to a template file or folder, whose relative images
  resolve from the template's folder. `build`, `preview`, and `export` load it, preview
  serves its images and reloads when it changes, `init --template` starts a deck with one,
  and the container image includes the built-in templates. See `docs/templates.md`;
  `examples/templates` is a deck with its own local template and assets.
  `loadPresentation`, `fileRenderOptions`, `loadTemplate`, `builtInTemplates`,
  `templateSchema`, `parseTemplate`, `mergeTokens`, and `cssVariables` are exported;
  `renderPresentation` takes `template` and `templateBaseUrl` options and throws for a
  presentation that names a template it was not given; `slideBackground` takes an
  optional template.
- `docker/Dockerfile` and a `cli` Compose profile run the CLI with Node.js, the pinned
  Chromium, and Noto CJK/Liberation fonts bundled, as a non-root user with a read-only root
  filesystem and one `/work` mount. `preview` is not supported in the container, and the
  image is a packaged CLI, not an export service.
- Slide backgrounds. `backgrounds` sets a default and one per layout, and a slide's own
  `background` overrides them or turns them off with `"none"`. A source is an image or a
  Math Background Studio share link (`https://bg.gordonkit.com/studio#d=…`), drawn by the
  studio's `/render` page. Export captures each background as a 1920 × 1080 PNG and writes it
  into the slide's PowerPoint background (`<p:bg>`), storing identical images once. Custom
  HTML can use the same `[data-pptx-background]` layer. Background layers are excluded from
  overlap warnings.

### Changed

- SlideForge is licensed under the Apache License 2.0 instead of MIT, with a `NOTICE` file.
  Copies obtained under MIT before this change keep their MIT terms.
- `dom-to-pptx` is a development dependency: the build bundles it into
  `dist/exporters/engine.js` and Node never loads it, so installing SlideForge no longer
  installs it, Puppeteer, or the Chrome that Puppeteer downloads.
- `init` creates missing parent folders of the new JSON instead of failing with `ENOENT`,
  and an existing JSON fails with "… already exists; init never overwrites a file" instead
  of `EEXIST`.
- The slide canvas is 1920 × 1080 CSS pixels instead of 1280 × 720, and every layout,
  spacing, type, and chart token is scaled by 1.5 to match. Exported PowerPoint slides keep
  the same size, positions, and font sizes; card and table borders are 2px (1 pt). Custom
  HTML slides and `validateLayout` callers that relied on the 1280 × 720 default must update.
- `preview` listens on port 5180 by default instead of 5173, Vite's own default, which
  other local Vite projects often hold. The default is exported as `DEFAULT_PREVIEW_PORT`;
  `--port` still overrides it.
- `preview` reloads the browser when the JSON or a file beside it is saved, shows invalid
  JSON as an error page that recovers once fixed, and scales slides to fit the window.
- Error messages are written for people. Schema problems list each path with its one-based
  slide number instead of printing raw Zod JSON, unknown layouts and block types name the
  valid values, malformed JSON names the file, and a missing local image names the resolved
  path instead of an `ENOENT` error. `describePresentationError` and `readPresentationFile`
  are exported for programmatic use.

### Fixed

- Exported text boxes are widened to tolerate PowerPoint font metrics, so page numbers,
  footers, and CJK punctuation no longer wrap onto an extra line. Tune or disable this with
  the `textSlack` export option.
- CJK text in exported PPTX uses Microsoft JhengHei as its East Asian font instead of Arial,
  matching the browser on Windows. Override it with the `eastAsianFont` export option.
- CLI integration tests no longer time out on Windows.
- Layout validation no longer reports clipped text for fonts taller than their line height,
  such as a Segoe UI title at 1.2 leading, which blocked export of decks with nothing clipped.
