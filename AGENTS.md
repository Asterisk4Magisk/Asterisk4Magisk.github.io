# AGENTS.md

Guidance for coding agents working on the Asterisk App Family website (`https://asterisk4magisk.github.io`). It is a VitePress site for three Android apps: **AsteriskNG** (Xray), **AsteriskMETA** (Mihomo / Meow), and **AsteriskBOX** (sing-box).

## Commands

```sh
npm ci          # install (Node.js 24, same as CI)
npm run dev     # local dev server — trusted networks only
npm run build   # production build into site/.vitepress/dist
npm run preview # serve the last build
```

There is no test or lint script. `npm run build` is the required check before every commit. `preview` serves a fixed build, so restart it after rebuilding.

## Layout

```text
site/
  index.md                    # language gateway (layout: false), redirects to /zh-cn/ or /en/
  zh-cn/ en/                  # one directory per locale, mirrored file for file
    index.md                  # homepage (hero + <HomeSections />)
    guide/*.md                # user guide
    changelog/index.md        # changelog overview
    changelog/{ng,meta,box}.md
  public/                     # static assets (app icons, brand, og.png)
  .vitepress/
    config.mts                # locales, top nav, guide sidebar, search
    theme/
      index.ts                # theme slots (hero image, not-found redirect, locale sync)
      site-content.mjs        # product facts and homepage copy
      locale-routing.mjs      # supported locales and path helpers
      components/*.vue
      styles.css
```

`site/.vitepress/dist` and `cache` are build output and git-ignored. Files at the repository root (this file, `README.md`) are outside `site/` and are not published.

## When an app ships

Treat “已发布新版本，帮我维护站点” as a request to update the guide and changelogs in both languages. Check all three apps independently unless the maintainer specifies a subset. Start with `git status --short` in the website repository and preserve unrelated changes.

| App | Guide and changelog filename | Core guide | Pinned library |
| --- | --- | --- | --- |
| AsteriskNG | `ng.md` | `core-xray.md` | AndroidLibXrayLite |
| AsteriskMETA | `meta.md` | `core-mihomo.md` | AndroidLibClashLite |
| AsteriskBOX | `box.md` | `core-singbox.md` | AndroidLibBoxLite |

1. **Identify missing releases** by comparing GitHub Releases with both `guide/index.md` version tables and the newest heading in each app's changelogs. Check back to the last documented tag. If several stable versions are missing, work through them oldest to newest and prepend each entry once.

   ```text
   gh release list -R Asterisk4Magisk/<App> --exclude-drafts --exclude-pre-releases --json tagName,publishedAt
   gh release view <tag> -R Asterisk4Magisk/<App> --json tagName,publishedAt,body
   ```

2. **Verify what shipped** by comparing consecutive stable tags. In the shared workspace, app checkouts are at `../../<App>` relative to this repository. Inspect the commits, settings screens, defaults and affected code at the released tag. If tags are missing locally, use the tagged source and compare view on GitHub. Exclude local edits and unreleased changes. Verify shared features in each affected app before reusing wording.
3. **Check bundled cores** in the tagged `buildSrc/src/main/kotlin/BuildConfig.kt`. Verify upstream versions against the pinned library tag, including Mihomo and Meow separately. A stable app can bundle a prerelease core. Keep its full version suffix.
4. **Update the guides and version tables** to the latest stable release of each affected app. Search both locales for stale labels, defaults and instructions in the app and core guides, `getting-started.md`, `common.md`, `run-modes.md`, `automation.md` and `faq.md`. For example, moving a service switch also changes the first-connection steps. Update homepage copy only when the product facts change.

## Locales

- Mirror file names, section structure and meaning in `site/zh-cn/` and `site/en/`. Write naturally in each language and follow the surrounding style. Keep each pair in the same commit.
- Use **bold** for UI labels. Under the released app's `app/src/main/res/`, check `values-zh-rCN/strings.xml` for Chinese and `values/strings.xml` for English. Verify the menu path in the UI code.
- Keep established terms such as WebSocket Early Data in English. Preserve protocol names, field names and literal values such as `headerType` and `none`. Describe experimental features as “实验性” / “experimental”, never “试用” / “trial”.
- Paths without a locale prefix (`/changelog/`, `/guide/faq`) are redirected client-side to the preferred locale by `NotFoundRedirect.vue` and `LanguageRedirect.vue`. Do not add duplicate unprefixed pages.
- A new locale needs its own lowercase directory, an entry in `config.mts` `locales`, `SUPPORTED_LOCALES` in `locale-routing.mjs`, and copy in `site-content.mjs`.

## Guide (`guide/`)

- Describe how to use the current release. Keep steps, required permissions, compatibility limits and warnings that affect a user's choice or result. Put release history, including changes to loaders, in the changelog.
- Apply this standard throughout the guide. Skip obvious UI behavior and incidental details such as how individual connections can differ from the outbound shown on Home. Explain shared actions like stopping the service once. Mention modes, editions or Android versions only where behavior differs.
- Keep precise implementation details in `core-*.md` and `::: details` blocks. Update them when behavior changes and preserve their technical depth.
- Use relative links to the target locale's actual anchors (`./box#plugins`, `./ng#订阅分组`). When renaming a linked heading, retain its previous anchor with an explicit `{#id}`.
- The guide sidebar is built by `guideSidebar()` in `config.mts`; new guide pages must be added there for both locales. Do not link the changelog from the guide.

## Changelog (`changelog/`)

- One page per app per locale, reached from the **Changelog** dropdown in the top nav. The homepage has no changelog entry.
- List **stable app releases** only. Skip drafts, betas and release candidates. Keep previous entries intact and put the newest release first. Use this heading format for each release.

  ```md
  ## 1.1.26 · 2026-11-05 {#v1-1-26}
  ```

  For tag `v1.1.26`, display `1.1.26` and use `v1-1-26` as the anchor. Take the UTC date from `publishedAt`.
- Bullets start with one category label: `**新增**` / `**改进**` / `**修复**` / `**核心**` / `**其他**` in Chinese, `**New**` / `**Improved**` / `**Fixed**` / `**Core**` / `**Other**` in English.
- Group related commits by what changed for users. Explain the effect or action in a short sentence. Omit routine dependencies, build work, CI, refactors and cosmetic tweaks. Record verified proxy core version changes under the core label.
- Link to the relevant guide section when one exists (`../guide/box#plugins`). In `changelog/index.md` use absolute links (`/zh-cn/changelog/ng`), because the page can be opened without a trailing slash.

## Homepage and theme

- Product names, cores, icons, and release URLs live in `site-content.mjs`; reuse them instead of hard-coding in components.
- Colors and spacing go through VitePress CSS variables in `styles.css`; check light and dark themes and a phone-width viewport after layout changes.
- The browser tab title is intentionally fixed to the site title (`transformPageData` in `config.mts`).

## Release checks

- Review `git diff` and run `git diff --check` and `npm run build` even when no commit is requested.
- Check that both version tables match the latest stable headings, each new version appears once per locale, dates and categories agree, and historical entries are unchanged.
- Check links in the built guide and changelog pages under `site/.vitepress/dist/`. Resolve each internal link relative to its page and verify the decoded fragment against the target HTML's `id` attributes. Include links to renamed sections.
- Report the versions covered, validation results, any unverified items and whether changes are local or published.

## Commits and deployment

- By default leave maintenance changes unstaged. Commit or push only when requested. A request to “commit 并 push” authorizes both.
- Keep one logical change per commit. Use `site: <imperative summary>` for content and theme changes, or `ci:`, `chore:`, `style:` as appropriate. For releases, commit guides first and changelogs second, including only the affected apps and files. Follow the recent `git log` format and run `npm run build` before each commit.

  ```text
  site: document NG <version>, META <version> and BOX <version>
  site: add changelog entries for NG <version>, META <version> and BOX <version>
  ```

- Pushing to `main` publishes GitHub Pages through `.github/workflows/deploy-pages.yml`. Verify the remote tip and working tree, find the deployment with `gh run list --workflow deploy-pages.yml --commit <sha>`, and follow it with `gh run watch <run-id> --exit-status`. Report the deployment result and link to the run.
- Never commit build output, `node_modules`, or editor folders.
