```
diff --git a/codetrove-modular-react-static-ghpages.md b/codetrove-modular-react-static-ghpages.md
deleted file mode 100644
index a3b6882..0000000
--- a/codetrove-modular-react-static-ghpages.md
+++ /dev/null
@@ -1,367 +0,0 @@
-# CodeTrove — Modular React Static GitHub Pages Architecture
-
-## Branch
-
-`feat/modular-react-static-ghpages`
-
-## Target
-
-Static React/Vite deployment to:
-
-`https://yash-777.github.io/CodeTrove/#/`
-
-## What changed
-
-This change converts the CodeTrove application shell to a modular architecture suitable for GitHub Pages static hosting while keeping existing pages, routes, sidebar behavior, and component imports intact.
-
-### 1. GitHub Pages routing
-
-- Replaced `BrowserRouter` with `HashRouter` in `src/App.jsx`.
-- Existing route definitions remain unchanged.
-- Static URLs use the hash portion, for example:
-  - `/#/`
-  - `/#/signin`
-  - `/#/content/tree/...`
-- Vite uses `/CodeTrove/` as the production base only when `GITHUB_PAGES=true`.
-- Local development continues to use `/` as the base.
-
-### 2. Vite configuration
-
-Updated `vite.config.js` to:
-
-- remove the Express `/api` proxy
-- remove the CSV test-user Vite plugin
-- use `base: '/CodeTrove/'` for GitHub Pages
-- use `base: '/'` locally
-- keep `dist` as the output directory
-- add aliases:
-  - `@modules`
-  - `@components`
-  - `@utils`
-  - `@data`
-- preserve configurable source-map behavior
-
-### 3. Modular authentication
-
-Added:
-
-```text
-src/modules/auth/
-├── AuthContext.jsx
-└── services/
-    ├── testAuthService.js
-    └── firebaseAuthService.js
-```
-
-`AuthContext` owns the application authentication state and delegates authentication operations to a service.
-
-The default service is `testAuthService`.
-
-The future Firebase migration is intentionally isolated to the service selection in `AuthContext.jsx`:
-
-```js
-import { testAuthService } from './services/testAuthService.js';
-// import { firebaseAuthService } from './services/firebaseAuthService.js'
-```
-
-Test accounts:
-
-| Role | Email | Password |
-|---|---|---|
-| Admin | `admin@test.com` | `admin123` |
-| Editor | `editor@test.com` | `editor123` |
-| Viewer | `viewer@test.com` | `viewer123` |
-
-Authentication state is persisted with:
-
-`codetrove_current_user`
-
-Async authentication operations simulate a 500 ms network delay.
-
-### Compatibility API
-
-The new auth context exposes the requested API:
-
-- `user`
-- `isAuthenticated`
-- `loading`
-- `error`
-- `signIn()`
-- `signUp()`
-- `signOut()`
-- `hasRole()`
-
-It also exposes compatibility values used by existing CodeTrove pages:
-
-- `profile`
-- `role`
-- `signOutCurrentDevice()`
-- `signOutOtherDevices()`
-
-This avoids changing existing pages/components unnecessarily.
-
-### Existing context imports
-
-Existing files that still import:
-
-```text
-src/context/AuthContext.jsx
-src/context/ThemeContext.jsx
-```
-
-continue to work through lightweight re-export compatibility modules. No application-page refactor is required.
-
-### Firebase placeholder
-
-`src/modules/auth/services/firebaseAuthService.js` provides the same core service interface and currently throws:
-
-`Error('Firebase auth not yet implemented')`
-
-No Firebase SDK is required by the static build.
-
-### Existing UsersPage compatibility
-
-`UsersPage` previously imported Firestore directly. Rather than modifying that existing page, the Vite configuration maps:
-
-```text
-firebase/firestore
-```
-
-to a local static compatibility adapter:
-
-```text
-src/firebase/firestore.js
-```
-
-The adapter reads and updates users through the test authentication store. This keeps the existing page source unchanged while removing the Firebase dependency from the build.
-
-## 4. Theme module
-
-Added:
-
-```text
-src/modules/theme/ThemeContext.jsx
-```
-
-Supported themes:
-
-- `light`
-- `dark`
-- `system`
-
-Persisted using:
-
-`codetrove_theme`
-
-The module:
-
-- updates `document.documentElement[data-theme]`
-- detects `prefers-color-scheme`
-- listens for system theme changes when `system` is selected
-- exposes `setTheme()`
-- exposes `cycleTheme()`
-
-Compatibility aliases `mode` and `setMode` remain available for existing components.
-
-## 5. Package changes
-
-Removed runtime dependencies:
-
-- `firebase`
-- `firebase-admin`
-- `express`
-- `cors`
-- `express-rate-limit`
-- `dotenv`
-
-Removed the `server` npm script.
-
-Added:
-
-```json
-"build:ghpages": "GITHUB_PAGES=true vite build"
-```
-
-Existing React/Vite/content dependencies remain.
-
-## 6. Development script
-
-`scripts/dev.js` no longer starts or advertises Firebase authentication or the CSV authentication plugin.
-
-The existing source-map command remains supported, including:
-
-```bash
-npm run dev generate_sourcemap=true
-npm run dev generate_sourcemap=false
-```
-
-The normal development application uses the browser-local test authentication service.
-
-## 7. GitHub Actions
-
-Added:
-
-```text
-.github/workflows/deploy-ghpages.yml
-```
-
-The workflow runs for:
-
-- pushes to `feat/modular-react-static-ghpages`
-- manual `workflow_dispatch`
-
----
-
-Build steps:
-
-1. Checkout
-2. Node.js 20
-3. Install dependencies -> `npm install`
-
-4. `npm run`
-<table>
-<thead>
-<tr>
-<td>Development</td>
-<td>Production Build (GitHub Pages)</td>
-</tr>
-</thead>
-<tbody>
-<tr>
-<td>
-
-```bash
-# Run dev server (http://localhost:5173)
-npm run dev
-
-# Test routes work with hash routing
-# Navigate to: http://localhost:5173/#/learn/java
-```
-
-</td>
-<td>
-
-```bash
-# Build exactly as GitHub Pages will
-npm run build:ghpages
-
-# Preview the production build
-npm run preview
-
-# Then visit: http://localhost:4173/#/
-```
-
-5. Upload `./dist`
-6. Deploy with `actions/deploy-pages@v4`
-
-The GitHub Pages environment receives the generated deployment URL.
-
-</td>
-</tr>
-</tbody>
-</table>
-
-
-
-
----
-
-## 8. Static deployment architecture
-
-```text
-Browser
-  │
-  ├── HashRouter
-  │     └── /CodeTrove/#/...
-  │
-  ├── React UI
-  │
-  ├── AuthContext
-  │     └── testAuthService
-  │           └── localStorage
-  │
-  ├── ThemeContext
-  │     └── localStorage + system preference
-  │
-  └── Static content
-        └── JSON / Markdown / bundled application assets
-
-GitHub Pages
-  └── dist/
-```
-
-There is no Express API dependency in the static deployment path.
-
-## 9. Existing functionality preserved
-
-The change intentionally does not rewrite existing application pages such as:
-
-- Dashboard
-- CategoryPage
-- TopicPage
-- NavigationPage
-- Sidebar
-- Header
-- compiler/tools pages
-- store pages
-- authentication forms
-
-Existing route definitions remain intact.
-
-## 10. Validation performed
-
-### Patch validation
-
-- `git apply --check` — passed
-- Patch applied cleanly to a fresh copy of the supplied CodeTrove ZIP.
-- `git diff --check` — passed
-- No forbidden Firebase/Express dependencies remain in `package.json`.
-- `BrowserRouter` is no longer used in `src/App.jsx`.
-- Required module files exist.
-- GitHub Pages workflow exists.
-
-### Build limitation in this environment
-
-The actual Vite build could not be executed in the generation environment because npm dependencies were not cached and access to the npm registry timed out.
-
-Run locally after applying the patch:
-
-```bash
-npm install
-npm run build:ghpages
-```
-
-Then verify the generated `dist/` directory.
-
-## 11. Local verification checklist
-
-```bash
-npm install
-npm run build:ghpages
-npm run dev
-```
-
-Verify:
-
-- `http://localhost:5173/#/`
-- `http://localhost:5173/#/signin`
-- `admin@test.com / admin123`
-- refresh keeps the authenticated user
-- editor/viewer roles enforce existing `RequireRole` routes
-- theme selection persists after refresh
-- existing content routes load using hash URLs
-
-For GitHub Pages, verify:
-
-`https://yash-777.github.io/CodeTrove/#/`
-
-## 12. Firebase migration path
-
-When Firebase is ready:
-
-1. Implement the methods in `src/modules/auth/services/firebaseAuthService.js`.
-2. Switch the service used by `AuthContext.jsx`.
-3. Keep the existing component API unchanged.
-4. Deploy using the same GitHub Actions workflow.
-
-The UI should continue consuming the authentication abstraction rather than depending directly on Firebase.
diff --git a/src/components/ImageLightbox.css b/src/components/ImageLightbox.css
new file mode 100644
index 0000000..eab761e
--- /dev/null
+++ b/src/components/ImageLightbox.css
@@ -0,0 +1,74 @@
+.img-lightbox__backdrop {
+  position: fixed;
+  inset: 0;
+  z-index: 10000;
+  display: flex;
+  align-items: center;
+  justify-content: center;
+  padding: 1rem;
+  background: rgba(0, 0, 0, 0.75);
+}
+
+.img-lightbox {
+  display: flex;
+  flex-direction: column;
+  max-width: 96vw;
+  max-height: 94vh;
+  border-radius: 10px;
+  overflow: hidden;
+  background: var(--color-bg-primary, #fff);
+  color: var(--color-text-primary, #111);
+  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
+}
+
+.img-lightbox__bar {
+  display: flex;
+  align-items: center;
+  justify-content: space-between;
+  gap: 1rem;
+  padding: 0.5rem 0.75rem;
+  border-bottom: 1px solid var(--color-border, #ddd);
+  font-size: 0.85rem;
+}
+
+.img-lightbox__meta { opacity: 0.8; }
+.img-lightbox__actions { display: flex; gap: 0.5rem; flex: none; }
+
+.img-lightbox__actions button {
+  cursor: pointer;
+  padding: 0.25rem 0.7rem;
+  border: 1px solid var(--color-border, #ccc);
+  border-radius: 6px;
+  background: var(--color-bg-secondary, #f3f3f3);
+  color: inherit;
+  font: inherit;
+}
+.img-lightbox__actions button:hover { border-color: var(--color-accent, #0969da); }
+
+.img-lightbox__body {
+  display: flex;
+  align-items: center;
+  justify-content: center;
+  padding: 1rem;
+  overflow: auto;
+  background: var(--color-bg-secondary, #fafafa);
+}
+.img-lightbox__body.is-full { display: block; }   /* allows scroll in both directions */
+
+/* Fit-to-screen */
+.img-lightbox__img {
+  display: block;
+  max-width: calc(96vw - 2rem);
+  max-height: calc(94vh - 5rem);
+  width: auto;
+  height: auto;
+}
+.img-lightbox__img.is-svg { min-width: min(600px, 90vw); }  /* lets small SVGs scale up */
+
+/* Full size = natural pixel dimensions, scrollable */
+.img-lightbox__img.is-full {
+  max-width: none;
+  max-height: none;
+  min-width: 0;
+}
+.img-lightbox__img.is-full.is-svg { min-width: 1200px; }    /* SVGs with no intrinsic size */
\ No newline at end of file
diff --git a/src/components/ImageLightbox.jsx b/src/components/ImageLightbox.jsx
new file mode 100644
index 0000000..f272712
--- /dev/null
+++ b/src/components/ImageLightbox.jsx
@@ -0,0 +1,84 @@
+import { useEffect, useState } from 'react';
+import { createPortal } from 'react-dom';
+import './ImageLightbox.css';
+
+const SVG_RE = /\.svg(?:[?#].*)?$/i;
+export const isSvgSrc = (src) => typeof src === 'string' && SVG_RE.test(src.trim());
+
+export default function ImageLightbox({ src, alt = '', className = '', width, height, ...props }) {
+  const [open, setOpen] = useState(false);
+  const [fullSize, setFullSize] = useState(false);
+  const [natural, setNatural] = useState({ w: 0, h: 0 });
+  const svg = isSvgSrc(src);
+
+  const close = () => { setOpen(false); setFullSize(false); };
+
+  // Esc to close + lock page scroll while the popup is open
+  useEffect(() => {
+    if (!open) return undefined;
+    const onKey = (e) => e.key === 'Escape' && close();
+    const prevOverflow = document.body.style.overflow;
+    document.body.style.overflow = 'hidden';
+    document.addEventListener('keydown', onKey);
+    return () => {
+      document.body.style.overflow = prevOverflow;
+      document.removeEventListener('keydown', onKey);
+    };
+  }, [open]);
+
+  const handleOpen = (e) => {
+    if (e.target.closest('a')) return; // image wrapped in a link: let the link work
+    setOpen(true);
+  };
+
+  const specified = width || height ? `${width || 'auto'} × ${height || 'auto'}` : null;
+  const naturalLabel = natural.w ? `${natural.w} × ${natural.h}px` : 'not specified';
+
+  return (
+    <>
+      <img
+        className={`${className} ${svg ? 'markdown-svg' : ''} markdown-zoomable`.trim()}
+        src={src}
+        alt={alt}
+        width={width}
+        height={height}
+        loading="lazy"
+        role="button"
+        tabIndex={0}
+        title="Click to enlarge"
+        onClick={handleOpen}
+        onKeyDown={(e) => (e.key === 'Enter' || e.key === ' ') && (e.preventDefault(), setOpen(true))}
+        {...props}
+      />
+
+      {open && createPortal(
+        <div className="img-lightbox__backdrop" onClick={close} role="dialog" aria-modal="true">
+          <div className="img-lightbox" onClick={(e) => e.stopPropagation()}>
+            <div className="img-lightbox__bar">
+              <span className="img-lightbox__meta">
+                {svg ? 'SVG' : 'Image'} · Natural: {naturalLabel}
+                {specified ? ` · Specified: ${specified}` : ''}
+              </span>
+              <div className="img-lightbox__actions">
+                <button type="button" onClick={() => setFullSize((v) => !v)}>
+                  {fullSize ? 'Fit to screen' : 'Full size'}
+                </button>
+                <button type="button" onClick={close} aria-label="Close">✕</button>
+              </div>
+            </div>
+
+            <div className={`img-lightbox__body${fullSize ? ' is-full' : ''}`}>
+              <img
+                src={src}
+                alt={alt}
+                className={`img-lightbox__img${fullSize ? ' is-full' : ''}${svg ? ' is-svg' : ''}`}
+                onLoad={(e) => setNatural({ w: e.target.naturalWidth, h: e.target.naturalHeight })}
+              />
+            </div>
+          </div>
+        </div>,
+        document.body
+      )}
+    </>
+  );
+}
\ No newline at end of file
diff --git a/src/components/MarkdownContent.css b/src/components/MarkdownContent.css
index 63c8852..a547f3a 100644
--- a/src/components/MarkdownContent.css
+++ b/src/components/MarkdownContent.css
@@ -7,6 +7,20 @@
   color: var(--color-text-primary);
   line-height: 1.3;
 }
+/* SVG variant of .markdown-image */
+.markdown-svg {
+  display: block;
+  max-width: 100%;
+  height: auto;
+  min-width: 120px;              /* avoids collapse when the SVG has no width/height */
+  margin: 1rem auto;
+  padding: 0.5rem;
+  border-radius: 8px;
+  background: var(--color-bg-secondary);  /* keeps transparent SVGs readable in dark mode */
+}
+
+.markdown-zoomable { cursor: zoom-in; }
+.markdown-zoomable:focus-visible { outline: 2px solid var(--color-accent); outline-offset: 2px; }
 
 .markdown-h1 { font-size: 2rem; font-weight: 700; margin: 1.5rem 0 1rem; }
 .markdown-h2 { font-size: 1.5rem; font-weight: 600; margin: 1.25rem 0 0.75rem; border-bottom: 2px solid var(--color-border); padding-bottom: 0.5rem; }
@@ -68,7 +82,7 @@
   color: var(--color-text-primary);
 }
 
-.markdown-th,
+/* .markdown-th,
 .markdown-td {
   padding: 0.75rem;
   text-align: left;
@@ -81,7 +95,7 @@
   font-weight: 600;
 }
 
-.markdown-tr:nth-child(even) { background-color: color-mix(in srgb, var(--color-bg-secondary) 45%, transparent); }
+.markdown-tr:nth-child(even) { background-color: color-mix(in srgb, var(--color-bg-secondary) 45%, transparent); } */
 .markdown-a { color: var(--color-accent); text-decoration: none; }
 .markdown-a:hover { text-decoration: underline; }
 
@@ -97,8 +111,8 @@
 .markdown-details[open] > .markdown-summary { margin-bottom: 0.75rem; }
 
 [data-theme='dark'] .markdown-inline-code { background-color: rgba(255, 255, 255, 0.1); }
-[data-theme='dark'] .markdown-th { background-color: rgba(255, 255, 255, 0.1); }
-[data-theme='dark'] .markdown-tr:nth-child(even) { background-color: rgba(255, 255, 255, 0.04); }
+/* [data-theme='dark'] .markdown-th { background-color: rgba(255, 255, 255, 0.1); }
+[data-theme='dark'] .markdown-tr:nth-child(even) { background-color: rgba(255, 255, 255, 0.04); } */
 
 .markdown-alert {
   --alert-color: #0969da;
@@ -159,4 +173,45 @@
   font-size: 0.85em;
   line-height: 1.2;
   white-space: nowrap;
-}
\ No newline at end of file
+}
+
+/* ---------- Word-style tables (defaults come from :root) ---------- */
+:root {
+  --tbl-color: #4472c4;
+  --tbl-head-text: #ffffff;
+}
+/* Optional per-table override via wrapper div (still works, no longer required) */
+.md-table-orange { --tbl-color: #ed7d31; }
+.md-table-gray   { --tbl-color: #7f7f7f; }
+.md-table-gold   { --tbl-color: #ffc000; --tbl-head-text: #1f1f1f; }
+.md-table-blue   { --tbl-color: #4472c4; }
+.md-table-green  { --tbl-color: #70ad47; }
+
+.markdown-table {
+  --tbl-band: color-mix(in srgb, var(--tbl-color) 16%, transparent);
+  --tbl-line: color-mix(in srgb, var(--tbl-color) 55%, transparent);
+  /* border: 1px solid var(--tbl-line); */
+  box-sizing: border-box;
+}
+
+.markdown-th,
+.markdown-td {
+  padding: 0.2rem 0.3rem;  /* padding: 0.6rem 0.75rem;  */
+  /* text-align: left; */
+  vertical-align: top;
+  border: 2px solid var(--tbl-line); /* border: 1px solid var(--tbl-line); */
+}
+
+.markdown-th {
+  background: var(--tbl-color);
+  color: var(--tbl-head-text);
+  font-weight: 700;
+  border-color: var(--tbl-color);
+}
+
+/* Banded body rows: odd = light tint, even = no color */
+.markdown-tbody .markdown-tr:nth-child(odd)  { background: var(--tbl-band); }
+.markdown-tbody .markdown-tr:nth-child(even) { background: transparent; }
+
+/* HTML tables that put the header <tr> inside <tbody>: don't tint it */
+.markdown-tbody .markdown-tr:has(> .markdown-th) { background: transparent; }
diff --git a/src/components/MarkdownContent.jsx b/src/components/MarkdownContent.jsx
index 2f95bb8..c7c9f29 100644
--- a/src/components/MarkdownContent.jsx
+++ b/src/components/MarkdownContent.jsx
@@ -18,6 +18,7 @@ import RunnableCode from './CodeRunner/RunnableCode.jsx';
 import MermaidDiagram from './MermaidDiagram.jsx';
 import './MarkdownContent.css';
 import remarkInlineMarks from './remarkInlineMarks';
+import ImageLightbox from './ImageLightbox.jsx';
 
 import { Children, cloneElement, isValidElement } from "react";
 
@@ -114,9 +115,25 @@ function resolveMarkdownImageSrc(src) {
     return normalizedSrc;
   }
 
-  const publicPath = normalizedSrc.replace(/^\/?public\//, '');
-  if (publicPath !== normalizedSrc || normalizedSrc.startsWith('/')) {
-    return `${import.meta.env.BASE_URL}${publicPath.replace(/^\/+/, '')}`;
+  const base = import.meta.env.BASE_URL || '/';
+
+  // Already prefixed with the deploy base (e.g. /CodeTrove/svg/JVM.svg)
+  if (base !== '/' && normalizedSrc.startsWith(base)) {
+    return normalizedSrc;
+  }
+
+  // Strip Vite's public/ source prefix and any leading slashes or ./
+  const publicPath = normalizedSrc
+    .replace(/^\.?\/?public\//, '')
+    .replace(/^\.?\/+/, '');
+
+  // Root-relative, public/-prefixed, or a bare svg/... path -> resolve against base
+  if (
+    normalizedSrc.startsWith('/') ||
+    publicPath !== normalizedSrc ||
+    /^(svg|images?|assets)\//i.test(publicPath)
+  ) {
+    return `${base.replace(/\/?$/, '/')}${publicPath}`;
   }
 
   return normalizedSrc;
@@ -276,7 +293,8 @@ export default function MarkdownContent({ children }) {
         ol: ({ node, ...props }) => <ol className="markdown-ol" {...props} />,
         li: ({ node, ordered: _ordered, ...props }) => <li className="markdown-li" {...props} />,
         img: ({ node, src, ...props }) => (
-          <img className="markdown-image" loading="lazy" src={resolveMarkdownImageSrc(src)} {...props} />
+          //<img className="markdown-image" loading="lazy" src={resolveMarkdownImageSrc(src)} {...props} />
+          <ImageLightbox className="markdown-image" src={resolveMarkdownImageSrc(src)} {...props} />
         ),
         table: ({ node, ...props }) => <table className="markdown-table" {...props} />,
         thead: ({ node, ...props }) => <thead className="markdown-thead" {...props} />,
diff --git a/src/components/TableColorPicker.jsx b/src/components/TableColorPicker.jsx
new file mode 100644
index 0000000..29a9e7b
--- /dev/null
+++ b/src/components/TableColorPicker.jsx
@@ -0,0 +1,47 @@
+import { useState } from 'react';
+import {
+  TABLE_PRESETS, getSavedTableColor, saveTableColor, resetTableColor,
+} from '../utils/tableTheme';
+
+export default function TableColorPicker() {
+  const [color, setColor] = useState(getSavedTableColor);
+
+  const pick = (hex) => { setColor(hex); saveTableColor(hex); };
+  const reset = () => { resetTableColor(); setColor(getSavedTableColor()); };
+
+  return (
+    <section>
+      <h3>Table color</h3>
+      <div style={{ display: 'flex', gap: 8, alignItems: 'center', flexWrap: 'wrap' }}>
+        {TABLE_PRESETS.map((p) => (
+          <button
+            key={p.name}
+            type="button"
+            title={p.name}
+            aria-label={p.name}
+            onClick={() => pick(p.color)}
+            style={{
+              width: 28, height: 28, borderRadius: 6, cursor: 'pointer',
+              background: p.color,
+              border: color.toLowerCase() === p.color ? '3px solid var(--color-text-primary)' : '1px solid var(--color-border)',
+            }}
+          />
+        ))}
+        <input type="color" value={color} onChange={(e) => pick(e.target.value)} aria-label="Custom color" />
+        <button type="button" onClick={reset}>Reset</button>
+      </div>
+
+      {/* Live preview, uses the real table classes */}
+      <table className="markdown-table" style={{ marginTop: 12 }}>
+        <thead className="markdown-thead"><tr className="markdown-tr">
+          <th className="markdown-th">Name</th><th className="markdown-th">Role</th>
+        </tr></thead>
+        <tbody className="markdown-tbody">
+          <tr className="markdown-tr"><td className="markdown-td">Ann</td><td className="markdown-td">Dev</td></tr>
+          <tr className="markdown-tr"><td className="markdown-td">Bob</td><td className="markdown-td">QA</td></tr>
+          <tr className="markdown-tr"><td className="markdown-td">Cy</td><td className="markdown-td">Ops</td></tr>
+        </tbody>
+      </table>
+    </section>
+  );
+}
\ No newline at end of file
diff --git a/src/data/navigation.js b/src/data/navigation.js
index f781ff6..74d5fe6 100644
--- a/src/data/navigation.js
+++ b/src/data/navigation.js
@@ -160,7 +160,7 @@ const tree = [
           { key: 'circuit-breaker-fallback', label: 'Circuit Breaker & Fallback', pages: {'circuit-breaker-fallback': 'Circuit Breaker Fallback'} },
         ] },
         { key: 'distributed-systems', label: 'Distributed Systems', pages: {'service-discovery': 'Service Discovery', 'config-server-vault': 'Config Server Vault', 'circuit-breaker': 'Circuit Breaker', 'distributed-tracing': 'Distributed Tracing', 'metrics-observability': 'Metrics Observability'} },
-        { key: 'messaging', label: 'Messaging', pages: {'kafka': 'Kafka', 'kafka-transactions': 'Kafka Transactions', 'message-brokers': 'Message Brokers'} },
+        /* { key: 'messaging', label: 'Messaging', pages: {'kafka': 'Kafka', 'kafka-transactions': 'Kafka Transactions', 'message-brokers': 'Message Brokers'} }, */
       ]},
       { key: 'javascript', label: 'JavaScript', pages: {'javascript-interview-questions': 'Javascript Interview Questions', 'frontend-architecture-interview': 'Frontend Architecture Interview'} },
       { key: 'system-design', label: 'System Design', pages: {'system-design-fundamentals': 'System Design Fundamentals', 'scalability': 'Scalability', 'availability-reliability': 'Availability Reliability', 'caching-strategies': 'Caching Strategies', 'rate-limiting': 'Rate Limiting'} },
diff --git a/src/data/topics/api-integration/resilience/idempotency/content.md b/src/data/topics/api-integration/resilience/idempotency/content.md
index 7849832..84ba9df 100644
--- a/src/data/topics/api-integration/resilience/idempotency/content.md
+++ b/src/data/topics/api-integration/resilience/idempotency/content.md
@@ -38,7 +38,7 @@ Payment processing, order creation, money transfers, ticket booking, subscriptio
 
 </details>
 
-<details>
+<details open>
 <summary><strong>2. Why do we need idempotency?</strong></summary>
 
 ## The real-world problem
@@ -112,6 +112,8 @@ sequenceDiagram
 
 </td></tr>
 
+<img src="\svg\api_retries_idempotency.svg" alt="" class="img-lightbox__img is-svg" width="600px" height="470">
+
 <tr><td><strong>Problem:</strong> the first request succeeded, but the client never saw the response. The retry created a second payment.</td><td><strong>Solution:</strong> the server recognizes the repeated request by its idempotency key and replays the stored result. The payment is not processed again.</td></tr>
 
 </tbody>
diff --git a/src/data/topics/interview-prep/microservices/messaging/kafka-transactions/content.md b/src/data/topics/interview-prep/microservices/messaging/kafka-transactions/content.md
deleted file mode 100644
index 7df51af..0000000
--- a/src/data/topics/interview-prep/microservices/messaging/kafka-transactions/content.md
+++ /dev/null
@@ -1,24 +0,0 @@
-# Kafka Transactions
-
-> Content placeholder: expand this page with project-specific examples, trade-offs, diagrams, and production incidents.
-
-<details>
-<summary>What is <strong>Kafka Transactions</strong>, why is it used in a production system, and what trade-offs should a senior engineer discuss?</summary>
-
-### Answer
-Add the concise definition first, then explain the request/data flow, failure modes, scalability implications, security considerations, observability, testing strategy, and a concrete production example.
-
-> **Note — what the interviewer is expecting:**
-> Explain the concept from first principles, connect it to a real system, identify trade-offs, and describe how you would diagnose or improve it rather than only giving a textbook definition.
-
-</details>
-
-## Related references
-
-- Add official documentation links and architecture diagrams here. Prefer primary sources such as Spring documentation, Apache Kafka documentation, Java documentation, AWS documentation, or the relevant project documentation.
-- If the same concept is covered elsewhere in CodeTrove, link to the canonical page with a new-tab HTML link so the interview context stays open.
-
-## Notes
-
-- Add diagrams/screenshots only from sources that permit reuse or link to the original documentation.
-- Add project-specific questions and answers below this template.
diff --git a/src/data/topics/interview-prep/microservices/messaging/kafka/content.md b/src/data/topics/interview-prep/microservices/messaging/kafka/content.md
deleted file mode 100644
index 8d5e12c..0000000
--- a/src/data/topics/interview-prep/microservices/messaging/kafka/content.md
+++ /dev/null
@@ -1,24 +0,0 @@
-# Kafka
-
-> Content placeholder: expand this page with project-specific examples, trade-offs, diagrams, and production incidents.
-
-<details>
-<summary>What is <strong>Kafka</strong>, why is it used in a production system, and what trade-offs should a senior engineer discuss?</summary>
-
-### Answer
-Add the concise definition first, then explain the request/data flow, failure modes, scalability implications, security considerations, observability, testing strategy, and a concrete production example.
-
-> **Note — what the interviewer is expecting:**
-> Explain the concept from first principles, connect it to a real system, identify trade-offs, and describe how you would diagnose or improve it rather than only giving a textbook definition.
-
-</details>
-
-## Related references
-
-- Add official documentation links and architecture diagrams here. Prefer primary sources such as Spring documentation, Apache Kafka documentation, Java documentation, AWS documentation, or the relevant project documentation.
-- If the same concept is covered elsewhere in CodeTrove, link to the canonical page with a new-tab HTML link so the interview context stays open.
-
-## Notes
-
-- Add diagrams/screenshots only from sources that permit reuse or link to the original documentation.
-- Add project-specific questions and answers below this template.
diff --git a/src/data/topics/interview-prep/microservices/messaging/message-brokers/content.md b/src/data/topics/interview-prep/microservices/messaging/message-brokers/content.md
deleted file mode 100644
index 1320a1c..0000000
--- a/src/data/topics/interview-prep/microservices/messaging/message-brokers/content.md
+++ /dev/null
@@ -1,24 +0,0 @@
-# Message Brokers
-
-> Content placeholder: expand this page with project-specific examples, trade-offs, diagrams, and production incidents.
-
-<details>
-<summary>What is <strong>Message Brokers</strong>, why is it used in a production system, and what trade-offs should a senior engineer discuss?</summary>
-
-### Answer
-Add the concise definition first, then explain the request/data flow, failure modes, scalability implications, security considerations, observability, testing strategy, and a concrete production example.
-
-> **Note — what the interviewer is expecting:**
-> Explain the concept from first principles, connect it to a real system, identify trade-offs, and describe how you would diagnose or improve it rather than only giving a textbook definition.
-
-</details>
-
-## Related references
-
-- Add official documentation links and architecture diagrams here. Prefer primary sources such as Spring documentation, Apache Kafka documentation, Java documentation, AWS documentation, or the relevant project documentation.
-- If the same concept is covered elsewhere in CodeTrove, link to the canonical page with a new-tab HTML link so the interview context stays open.
-
-## Notes
-
-- Add diagrams/screenshots only from sources that permit reuse or link to the original documentation.
-- Add project-specific questions and answers below this template.
diff --git a/src/data/topics/languages/java/content.md b/src/data/topics/languages/java/content.md
index a33f825..b93e139 100644
--- a/src/data/topics/languages/java/content.md
+++ b/src/data/topics/languages/java/content.md
@@ -15,12 +15,9 @@ _In the Java programming language, all source code is first written in plain tex
 | Figure showing MyProgram.java, compiler, MyProgram.class, Java VM, and My Program running on a computer. |
 | :--: |
 | ![MyProgram.java](https://docs.oracle.com/javase/tutorial/figures/getStarted/getStarted-compiler.gif "An overview of the software development process.") |
+| ![](\svg\java-source-to-output.svg) |
 
-Because the Java VM is available on many different operating systems, the same .class files are capable of running on Microsoft Windows, the Solaris™ Operating System (Solaris OS), Linux, or Mac OS.
-
-| _Figure showing source code, compiler, and Java VM's for Win32, Solaris OS/Linux, and Mac OS_ |
-| :--: |
-| ![Figure showing source code, compiler, and Java VM's for Win32, Solaris OS/Linux, and Mac OS](https://docs.oracle.com/javase/tutorial/figures/getStarted/helloWorld.gif "Through the Java VM, the same application is capable of running on multiple platforms.") |
+Because the Java VM is available on many different operating systems, the same `.class` files are capable of running on Microsoft Windows, the Solaris™ Operating System (Solaris OS), Linux, or Mac OS.
 
 ---
 
diff --git a/src/data/topics/languages/java/core/jvm/content.md b/src/data/topics/languages/java/core/jvm/content.md
index fadedaa..2127897 100644
--- a/src/data/topics/languages/java/core/jvm/content.md
+++ b/src/data/topics/languages/java/core/jvm/content.md
@@ -2,6 +2,8 @@
 
 The Java Virtual Machine runs Java bytecode and provides a consistent execution model across operating systems. A Java source file is compiled into class files, then a JVM loads, verifies, links, and executes those classes.
 
+![](/svg/JVM.svg)
+
 ## Main subsystems
 
 A practical JVM mental model has four cooperating parts:
diff --git a/src/main.jsx b/src/main.jsx
index 62e4cd0..3a7ecc4 100644
--- a/src/main.jsx
+++ b/src/main.jsx
@@ -17,6 +17,9 @@ import { ThemeProvider } from './modules/theme/ThemeContext.jsx';
 import { ViewModeProvider } from './context/ViewModeContext.jsx';
 import './index.css';
 
+import { initTableTheme } from './utils/tableTheme';
+initTableTheme();
+
 ReactDOM.createRoot(document.getElementById('root')).render(
   <React.StrictMode>
     <ThemeProvider>
diff --git a/src/utils/tableTheme.js b/src/utils/tableTheme.js
new file mode 100644
index 0000000..12c394f
--- /dev/null
+++ b/src/utils/tableTheme.js
@@ -0,0 +1,43 @@
+const KEY = 'codetrove.tableTheme';
+
+export const TABLE_PRESETS = [
+  { name: 'Blue',   color: '#4472c4' },
+  { name: 'Orange', color: '#ed7d31' },
+  { name: 'Gray',   color: '#7f7f7f' },
+  { name: 'Gold',   color: '#ffc000' },
+  { name: 'Green',  color: '#70ad47' },
+];
+
+export const DEFAULT_TABLE_COLOR = TABLE_PRESETS[0].color;
+
+// Pick black or white header text for readable contrast
+function headText(hex) {
+  const n = parseInt(hex.slice(1), 16);
+  const [r, g, b] = [(n >> 16) & 255, (n >> 8) & 255, n & 255];
+  return (0.299 * r + 0.587 * g + 0.114 * b) > 160 ? '#1f1f1f' : '#ffffff';
+}
+
+export function applyTableColor(hex) {
+  const root = document.documentElement.style;
+  root.setProperty('--tbl-color', hex);
+  root.setProperty('--tbl-head-text', headText(hex));
+}
+
+export function getSavedTableColor() {
+  try { return localStorage.getItem(KEY) || DEFAULT_TABLE_COLOR; }
+  catch { return DEFAULT_TABLE_COLOR; }
+}
+
+export function saveTableColor(hex) {
+  try { localStorage.setItem(KEY, hex); } catch { /* ignore */ }
+  applyTableColor(hex);
+}
+
+export function resetTableColor() {
+  try { localStorage.removeItem(KEY); } catch { /* ignore */ }
+  applyTableColor(DEFAULT_TABLE_COLOR);
+}
+
+export function initTableTheme() {
+  applyTableColor(getSavedTableColor());
+}
\ No newline at end of file
```