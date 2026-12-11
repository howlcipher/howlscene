# HowlScene

HowlScene is an early implementation of an open-source website builder and reusable React rendering engine. The intended v1 combines guided editing, portable projects, cinematic themes, and complete static website export.

**Status: development preview. Not ready for public production use.** The guided
editor, shared renderer, three themes, local drafts, portable backups and static
ZIP export work together in automated browser journeys. The hosted editor is
available as a development preview; human usability and assistive-technology
review remain release gates.

## Project planning

The root `.howlproject` marker identifies the canonical HowlScene plan.
The development preview journal and [experiment acceptance criteria](docs/experiment/acceptance.md)
remain in this repository.


## Current scope

| Capability                                                           | Status                                                                            |
| -------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Shared renderer, validated configuration, meaningful static HTML/ZIP | Implemented and exercised at root/nested paths, JavaScript on/off                 |
| Lexical rich text and portable formatting                            | Implemented with round-trip and browser coverage                                  |
| Sections, layouts, visibility, ordering, Undo/Redo                   | Implemented and exercised in the complete journey                                 |
| Responsive uploaded images and alt text                              | Implemented, persisted, backed up and exported in browser tests                   |
| IndexedDB drafts and project backups                                 | Implemented; failure feedback, async races and competing tabs covered             |
| Desktop/tablet/phone previews                                        | Implemented; responsive and screenshot coverage                                   |
| Ink Wash, Cyberpunk, Modern Professional                             | Original layered scenery; automated comparisons, partial visual review            |
| Motion presets, entry/exit, parallax and reduced motion              | Implemented with lifecycle and browser regression coverage                        |
| Independent core and export packages                                 | Built tarballs installed in a separate typed browser consumer                     |
| William Elias example                                                | Shared-engine consumer with theme switching and public-source provenance          |
| GitHub Pages workflow                                                | Workflow source enabled; artifact and path checks pass                            |
| Public deployment and v1 release                                     | [Preview deployed](https://howlcipher.github.io/howlscene/); v1 not release-ready |

Read [the progress journal](PROGRESS.md) for current work, [acceptance traceability](docs/experiment/acceptance.md), and [measurement scope](docs/experiment/metrics.md). The [experiment baseline](docs/experiment/baseline.md) covers this conventional implementation only.

## Run locally

Use a supported Node.js version compatible with the locked toolchain, then run:

```sh
npm ci
npx playwright install chromium
npm run dev
```

Open the local address printed by Vite. This setup requires development tools. The hosted development preview is available at [howlcipher.github.io/howlscene](https://howlcipher.github.io/howlscene/).

```sh
npm run check
```

This runs the checks currently defined in the package scripts. Full release verification also includes coverage, independent SDK consumption, dependency/license audits, extracted-site deployment checks, and human accessibility/usability review. See [measurement commands](docs/experiment/metrics.md). Coverage results are recorded with each tested snapshot; automated checks do not establish WCAG conformance.

## Try the prototype

Change the title, heading, and introduction. Select a theme, then choose **Download my website**. Extract the ZIP and upload all extracted files to a static host. See [getting started](docs/users/getting_started.md) and [publishing](docs/users/publishing.md).

The editor offers a five-step beginner guide that can be skipped or reopened from **Getting started**. Drafts are saved in this browser and the editor reports save status. Storage can fail or be cleared. Use **Save project backup** to keep an editable copy. **Download my website** creates a separate published artifact. The **Cinematic Story** starter uses the shared site configuration and renderer; see [the cinematic story guide](docs/users/cinematic_story.md).

See the [cinematic Lorem Ipsum sample](./examples/ink-wash-story/) for a five-scene ink-wash story rendered by the shared cinematic engine, with original artwork, scene navigation, a scroll-scrubbed Camera Journey, and reduced-motion support. The editor also keeps finite scene-entry transitions as a separate choice. The user-supplied reference clip informed this sample's composition; the clip itself is not included in the repository. See the [video reference review](docs/reviews/video-reference-match.md) for the observed traits and verification notes.

## Architecture

`packages/core` owns validated configuration and semantic rendering. Theme manifests select safe shared treatments for cards, navigation, and section headings. Copy in sections with uploaded background images sits on an opaque theme-colored surface for predictable contrast in preview and export. `packages/export` validates input and creates static output using the same renderer. `apps/editor` owns browser controls. The exporter does not depend on editor state or components.

Read [the static export decision](docs/architecture/adr_001_static_export.md) for alternatives and limitations. The original portfolio remains outside this project and read-only. The William Elias example remains a separate developer integration; the Lorem Ipsum page is the cinematic visual sample.

The repository includes a pull-request artifact build and a manually dispatched
GitHub Pages workflow. A preview was deployed by manual dispatch. The publish
flag is now false. The named approval environments currently lack reviewer
protection, so do not treat the workflow's approval jobs as human approval or
the site as release-ready. Configure distinct reviewers before future publishes.
See the [Pages deployment guide](docs/developers/github_pages_deployment.md)
and [deployment decision](docs/architecture/adr_012_github_pages_release_gate.md).

## Contributing and licensing

Read [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md). Original code is licensed under [MIT](LICENSE). Dependency and asset redistribution review remains a release gate. This repository does not claim exclusive rights to the HowlScene name.

## Developer guides

See [configuration and extension contracts](docs/developers/contracts.md), [custom section registration](docs/developers/custom_sections.md), [package consumption](docs/developers/sdk.md), and [motion](docs/developers/motion.md). Custom themes and section renderers are trusted developer integrations; they do not require editor internals. Public API and export limitations remain documented development boundaries.
