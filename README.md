# Arc devbar

A bookmarklet that opens a small debug popup on any Arc XP (PageBuilder Fusion) page.
No dependencies.

It reads data already on the page and sends none of it anywhere. When the popup opens, it makes one request:
a tiny image from GitHub Pages, to check for a new version. The request does not include the address of the site
you are on; GitHub sees your IP address, as with any request.

## What it shows

- **Page:** deployment, arcSite, outputType, environment (dev / sandbox / staging / prod / local by hostname,
  plus `Fusion.environment.ENVIRONMENT`), engine version (`FUSION_RELEASE`), mxId, template, layout, lastModified, contextPath, spa.
- **Page / template:** big badge with the kind (`page` or `template`, from `Fusion.template`) and its id,
  "Copy id", a link to the PageBuilder editor, Composer (and "Edit in Composer" on a story) and `page-type` from `Fusion.metas`.
- **Metadata:** Page Metadata from PageBuilder (`Fusion.metas`): the raw value and, for `{{content...}}` tokens,
  the value resolved from `globalContent`. Fields that are not rendered in the head are marked "not in head".
- **Resolver:** Fusion does not expose the resolver name. The popup links to the Resolver Debugger with the
  current path prefilled, and for a template shows template id + global content source + query.
  The rendered template can differ from the resolver's default template (content2pageMapping).
- **Content sources (contentCache):** every content source a feature fetched during server render,
  with query, expires, lastModified and data (collapsed). Global content is not in this cache.
- **globalContent:** `_id`, `type`, `canonical_url`, headline, last update; a collapsible tree and a "Copy JSON" button.
- **globalContentConfig:** source and query.
- **Features:** every node from `Fusion.tree` (layout, sections, chains, features) with id and PageBuilder name;
  "Copy list" copies `type<TAB>id` of all features.
- **Move to block:** a button on every feature and chain. It scrolls to the block and frames it for 2 seconds,
  or says "Not on page" if the block has no visible element.
- **Block settings:** click a feature to see its custom fields, grouped as in PageBuilder: label, value, description
  and a mark on values changed in PageBuilder. There is a filter for changed fields only, "Copy JSON", and a fetch link
  for content sources. Values of secret-looking fields and values with an e-mail are hidden.
- **Quick links:** the same page with `?d=<deployment>`, with `?outputType=amp`,
  the content source via `/pf/api/v3/content/fetch/...`, and the Content API by `_id` (needs a token).
- **Other Fusion keys:** the rest of `window.Fusion`, as a lazy tree. `environment` is left out on purpose:
  it holds site env vars, only `ENVIRONMENT` and `FUSION_RELEASE` are shown.

## Install

Open https://code-store-platform.github.io/arc-devbar/dist/install.html and drag the button to your bookmarks bar.
Then open any Arc XP page and click the bookmark.

When a new version is out, the popup header shows an "Update to v2" link. Drag the button again and delete the old bookmark.

Close with `Esc`, the `×` button, or by clicking the bookmark again.
The popup lives in its own shadow DOM, so site styles do not leak in.

## Build

```
node build.js
```

Produces:
- `dist/bookmarklet.txt` - the `javascript:...` URL;
- `dist/install.html` - open locally and drag the button to the bookmarks bar;
- `dist/devbar.min.js` - the same code unencoded (handy for pasting into DevTools);
- `dist/version.svg` - its width is the version number, read by the popup's version check.

Before a release raise `VERSION` in `src/devbar.js`, otherwise nobody sees the update link.

Source: `src/devbar.js`. The build only strips comments and indentation and checks syntax; no minifier.

## Config

At the top of `src/devbar.js`:
- `PB_EDITOR_URLS` - PageBuilder editor: `/pagebuilder/experiences/{experience}/editor/curate/?p={id}` for a page,
  `?t={id}` for a template. Checked in the admin. The `&v=` (version) parameter the admin adds itself is not needed.
- `RESOLVER_DEBUG_URL` - `/pagebuilder/experiences/{experience}/tools/debugger?_website={site}&type=resolver-debugger&uri={path}`.
  Checked: site, type and URI are prefilled; you still click "Debug URI". The debugger shows the resolver
  (name, priority, pattern, default page/template, content source) and the template that was actually rendered.
  The resolver name is not exposed on the public page (Fusion, HTML, response headers).
- `PB_EXPERIENCE` - micro experience path segment, `_default` for the default MX. Other MXs are not handled yet.
- `ADMIN_HOSTS` - admin host per environment; `{org}` is taken from `<org>-<site>-<env>.web.arc-cdn.net`.
  Only `dev.{org}.arcpublishing.com` is checked so far.
- `CONTENT_HOSTS` - content host (Composer, Content API) per environment. Content has only sandbox and prod:
  local / dev / sandbox use `sandbox.{org}.arcpublishing.com`, staging / prod use `{org}.arcpublishing.com`
  (Arc docs "Arc XP environments": dev reads sandbox content, staging reads prod).
- `COMPOSER_URLS` - `https://{contentHost}/composer/` (shown whenever the org is known) and, on a story
  (`globalContent.type === 'story'` with `_id`), "Edit in Composer": `https://{contentHost}/composer/story/v2/edit/{id}`.
- `CONTENT_API_URL` - `https://api.{contentHost}/content/v4/?_id={id}`, so `api.sandbox.{org}...` for local / dev / sandbox.
- No org (custom domain) - no admin, Composer or Content API links.

Opening a template in the editor may show a "Draft out of date" dialog (Keep draft / Use shared).
Both buttons change the draft; close the tab if you only wanted to look.

## Notes

- Block settings and "Move to block" read the React fiber tree, which is not a public API. Without it, settings show
  raw values and "Move to block" says "Not on page".
- The tree is rendered lazily, so large `globalContent` objects do not slow the page down.
- On Fusion 7.x node ids live in `props.id`; layout sections have no `type` and are shown as `section`.
- A site with a strict Content Security Policy may block bookmarklets. Then paste `dist/devbar.min.js` into the DevTools console.
- `?outputType=amp` falls back to `default` if the bundle has no AMP output type; the popup shows the real outputType.
