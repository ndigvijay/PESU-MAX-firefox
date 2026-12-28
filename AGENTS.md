# PESU-MAX engineering guide (Firefox)

PESU-MAX for Firefox is a Manifest V2 add-on that adds a React side panel and small page-level enhancements to PESU Academy. It keeps user data in browser storage and talks directly to permitted PESU and supporting services; it does not use an application server or external database.

The Chrome extension lives in a separate repository, [PESU-MAX](https://github.com/ndigvijay/PESU-MAX), with its own copy of this source and its own `AGENTS.md`. See [Porting from Chrome](#porting-from-chrome).

## Firefox platform rules

- **Manifest V2:** the background is a persistent page (`background.scripts`), not a service worker. Host permissions go in `permissions`, the toolbar button is `browser_action`, and `web_accessible_resources` is a flat list of paths. Do not introduce MV3 keys such as `service_worker`, `host_permissions`, or `action`.
- **Extension APIs:** the code uses the callback-style `chrome.*` namespace, which Firefox supports. Keep using it so that code stays portable; do not mix in `browser.*`.
- **Downloads:** Firefox blocks `data:` URLs in `chrome.downloads.download()`. Create a `blob:` URL with `URL.createObjectURL()` and revoke it after the download has been queued, as `src/helpers/downloadController.js` does.
- **Extension URLs:** do not write `chrome-extension://` or `moz-extension://` URLs in CSS. Resolve the asset with `chrome.runtime.getURL()` and pass it through a CSS variable, as `themeApply.js` does with `--pesu-max-dark-logo`.
- **Add-on identity:** do not change `browser_specific_settings.gecko.id`. Firefox uses it to recognize updates to the published add-on.
- **Data consent:** `data_collection_permissions` in the manifest drives Firefox's built-in consent prompt. Keep it accurate when the data the add-on sends changes.
- **Browser versions:** the manifest requires Firefox 140 or newer. Babel targets Firefox 109 in both `babel.config.cjs` and `webpack.config.cjs`; change those two together.

## Architecture

Requests flow down through these layers, and results come back as message responses or `chrome.storage.onChanged` updates:

```text
React UI -> Redux action/thunk -> frontend service -> extension message/storage
         -> background page -> helpers/API/parsers -> extension storage
```

- `src/content/` owns content-script entry points and DOM enhancements to PESU Academy pages. `contentScript.jsx` mounts React into `#pesu-max-root` and starts the page features.
- `frontend/` owns the React UI: pages, components, Redux state, design tokens, shared styles, and constants.
- `src/background/background.js` is the central message router. It owns privileged and long-running work such as network requests, downloads, library access, and data synchronization.
- `src/services/` holds two kinds of module. Frontend-facing wrappers around extension messages or storage (`courseMaterialService`, `pyqService`, `gpaService`, `attendanceService`, `facultyService`, `resourceNotificationService`, `academySession`) are safe to import from the UI. Background-only integrations (`libraryPyq`, `libraryPaperResolver`, `libraryRequestCache`, `pesuStaff`) must not be imported from `frontend/` or `src/content/`.
- `src/helpers/` contains parsing, PESU API, download, batching, and conversion logic. Keep DOM rendering and React state out of helpers.
- `src/initalizers/` initializes and refreshes cached PESU data through alarms and cookie changes. Preserve the existing folder name; it matches the Chrome repository.
- `src/utils/` contains small extension API wrappers such as storage and cookie helpers, plus the shared storage keys.

Keep privileged work in the background page rather than the content script, which runs in a PESU Academy page. Although the background page is persistent, keep anything that must survive a browser restart in storage.

### Page scripts

Three kinds of script run on PESU Academy pages:

- **Main content script** (`contentScript.jsx`): runs after the page loads and owns the React UI and most DOM features.
- **Early content scripts** (`documentStart.js` and `*Start.js`): run at `document_start` to apply the theme, dock, top bar, and side-menu state before first paint. Keep them small and free of React.
- **Page-context scripts** (`mainWorld.js`, built as `content/*Main.js`): injected through a `<script>` tag so they can reach PESU's own JavaScript, such as jQuery. They cannot use `chrome.*` and share the page with PESU's code. Pass state through DOM attributes or events, and never pass them credentials.

## UI and theming

- Use React functional components and hooks. The application is a floating launcher plus a right-hand MUI `Drawer`; navigation is Redux state (`sidebar.currentPage`), not URL routing.
- Use MUI components and icons, and prefer the `sx` prop for component-specific styling. Reuse `frontend/styles/styles.js` for repeated style objects.
- Take colors from `frontend/Themes/theme.jsx` by role, not by hue. Do not hard-code hex or `rgba()` colors in components, and do not add MUI `ThemeProvider` or `createTheme`.
- Theme values are CSS variables defined in `public/content/themeTokens.css`. Add new color tokens to both the `:root` and `html[data-pesu-max-dark]` blocks, then expose them in `theme.jsx`.
- Tokens are `var()` strings, so do not derive colors from them in JavaScript with MUI `alpha()`/`lighten()`/`darken()` or hex-alpha suffixes. Add a tint or border token instead.
- Dark styles for PESU Academy pages belong in `public/content/themeDark.css`, scoped under `html[data-pesu-max-dark]`. Wrap dark overrides of MUI classes in `:where()` so component `sx` styles still win, and avoid `!important` in `sx`.
- Preserve compact type for the 400px side panel and clear hover, disabled, and focus states in both light and dark mode.
- Put components used by one feature in a feature subfolder, such as `components/CourseMaterial/`.
- Show loading, success, and failure states. Do not silently fail user-triggered operations. Give icon-only controls an `aria-label`.
- Manipulate the DOM directly only for PESU Academy elements that React does not own. Keep that code in `src/content/`, use unique `pesu-max-*` IDs/classes, and avoid replacing host nodes.

## State and data

State lives in one of these places:

- **Redux Toolkit:** shared UI and feature state. Add slices under `frontend/redux/`, register them in `store.jsx`, and use `createAsyncThunk` for request lifecycles.
- **Component state:** short-lived UI-only state such as dialog visibility and incomplete form values.
- **`chrome.storage.local`:** cached PESU data, preferences, and cross-context state. Subscribe to `chrome.storage.onChanged` when visible UI must react to background updates.
- **PESU Academy page storage:** `localStorage` holds copies of a few display settings so early content scripts can read them synchronously. `chrome.storage.local` stays the source of truth; update both together. The page can read this storage, so never put credentials, tokens, or student data in it.

Keep derived values in selectors or `useMemo`. Preserve the existing subject -> unit -> class selection cascade and indeterminate-checkbox behavior.

Frontend service functions should wrap `chrome.runtime.sendMessage` in a Promise, handle `chrome.runtime.lastError`, and reject structured error responses. Background handlers that respond asynchronously must return `true`. Use runtime ports for streamed progress, and clean up listeners when the operation ends.

## Data fetching and downloads

- Cache PESU data locally and use the initializer/alarm flow for refreshes. Maintain storage status keys so the UI can show background work.
- Keep network access within the hosts listed in the manifest's `permissions`. Add a host only for a necessary integration.
- Parse HTML in helpers; UI components should consume normalized data.
- Use bounded concurrency helpers for bulk requests and downloads. Preserve progress reporting and partial-failure summaries.
- Keep downloads, ZIP generation, PDF merging, and document conversion in the helper/service layer, not in React components.

## Sensitive areas

Take extra care in these areas, and call out any change to them when summarizing your work:

- **Saved sign-in:** "Keep me signed in" stores the PESU Academy username and password in extension storage. They are Base64-encoded, which is not encryption. Go through `src/helpers/academyCredentials.js`, store them only while the setting is on, delete them when it is turned off, and send them only to `https://www.pesuacademy.com`.
- **Session data:** never log or expose credentials, cookies, CSRF tokens, or response bodies containing student data.
- **PES library (PYQs):** the library is served over plain HTTP and uses a library account bundled with the add-on. Never send it a student's own credentials or data, and do not copy the account details into logs, docs, or other files.
- **iLovePDF:** Office files are uploaded to iLovePDF only when the user asks for merged PDF output. PDFs are merged locally. Do not upload anything else or trigger uploads in the background.
- **Privacy policy:** do not introduce telemetry, remote persistence, or new transmission of student data without an explicit product decision. Any change to what is collected, stored, or sent must update `privacy-policy/index.md`, `privacy-policy/index.html`, and, where relevant, `data_collection_permissions`.

## Build constraints

- `webpack.config.cjs` builds the background, the main content script, the early and page-context scripts, popup, and options. Code splitting and runtime chunks are intentionally disabled because each bundle must load independently.
- A new page script needs its own Webpack entry. Declare early content scripts under `content_scripts` in the manifest, and page-context scripts under `web_accessible_resources`.
- Static assets, including files in `public/content/`, must be copied through Webpack and declared in the manifest when Firefox requires it.
- Production bundles are minified without source maps. Keep the add-on reproducible from committed source, and commit `package-lock.json` with dependency changes.
- Popup and options are scaffolds; the primary experience is the injected content-script UI.

## Conventions

- Use JavaScript/JSX and the repository's existing import style; there is no TypeScript, router, in-repo test framework, lint command, or formatter configuration.
- Prefer descriptive names, small focused functions, and straightforward control flow. Do not add comments that merely narrate the code or leave console logs in user-facing paths.
- Define shared storage keys in `src/utils/storageKeys.js` and use the `load`, `save`, and `remove` helpers in `src/utils/storage.js`. Renaming a key loses existing users' data unless it is migrated.
- Name message actions in camelCase, handle them in `background.js`, and respond with `{ data }` or `{ error }`.
- The release version lives in `manifest.json`, not `package.json`. Use plain dot-separated numbers with no extra whitespace. Add user-visible changes to `change_log.json`, which the Changelog page displays.
- Write commit messages as `type: summary`, for example `fix:`, `feat:`, `refactor:`, or `chore: bump version`.

## Porting from Chrome

Shared UI, parsing, and feature changes usually belong in both repositories. Compare the files first and port the specific change; do not overwrite whole files, because the two copies differ in places.

Do not copy these directly from Chrome:

- `manifest.json`, `babel.config.cjs`, `webpack.config.cjs`, and `package.json`.
- Download code that builds `data:` URLs, including Chrome's `src/helpers/blobEncoding.js`.
- The `chrome-extension://` logo rule in `public/content/themeDark.css`.
- Browser-specific wording in the README and privacy policy.

The reverse also applies: `blob:` download code from this repository does not work in Chrome's service worker, which has no `URL.createObjectURL`.

## Verification

- Preserve unrelated working-tree changes. Check `git status` before editing.
- Run `npm run build` and `git diff --check` for code changes. Treat new build errors or warnings caused by a change as failures to resolve.
- Load `dist/manifest.json` through `about:debugging#/runtime/this-firefox` > **Load Temporary Add-on** to check behavior.
- For UI changes, verify empty, loading, error, and success states in both light and dark mode. For DOM integrations, also verify page reload and delayed-render behavior. For download changes, test a real download in Firefox.
