
`$ git diff -- . ':(exclude)*.svg' ':(exclude)*.patch' > D://svg-image-lightbox.patch`

```patch
diff --git a/src/components/DetailsToggleButton.css b/src/components/DetailsToggleButton.css
new file mode 100644
index 0000000..c9cf749
--- /dev/null
+++ b/src/components/DetailsToggleButton.css
@@ -0,0 +1,38 @@
+/* Heading row: title on the left, button pinned right.
+   The margin moves from the h1 to the row so spacing stays the same. */
+.content-page__header {
+  display: flex;
+  align-items: flex-start;
+  justify-content: space-between;
+  gap: 1rem;
+  margin-bottom: 0.75rem;
+}
+
+.content-page__header h1 {
+  margin: 0;
+  min-width: 0;
+}
+
+.details-toggle {
+  margin-left: auto;
+  flex-shrink: 0;
+  font: inherit;
+  font-size: 0.85rem;
+  line-height: 1.2;
+  padding: 0.35rem 0.75rem;
+  color: inherit;
+  background: transparent;
+  border: 1px solid currentColor;
+  border-radius: 6px;
+  opacity: 0.8;
+  cursor: pointer;
+}
+
+.details-toggle:hover {
+  opacity: 1;
+}
+
+.details-toggle:focus-visible {
+  outline: 2px solid currentColor;
+  outline-offset: 2px;
+}
diff --git a/src/components/DetailsToggleButton.jsx b/src/components/DetailsToggleButton.jsx
new file mode 100644
index 0000000..fff8379
--- /dev/null
+++ b/src/components/DetailsToggleButton.jsx
@@ -0,0 +1,64 @@
+import { useEffect, useRef, useState } from 'react';
+import './DetailsToggleButton.css';
+
+/**
+ * "Expand all / Collapse all" for every <details> inside `containerRef`.
+ *
+ * - Renders nothing when the content has no toggleable <details>.
+ * - <details open> elements authored as open are skipped (left exactly as they are).
+ * - The label follows the real state, so opening/closing a single <details> by hand keeps it in sync.
+ *
+ * Props
+ *  - containerRef: ref to the element that holds the rendered markdown
+ *  - watch:        value that changes when the content changes (e.g. the markdown body)
+ */
+export default function DetailsToggleButton({ containerRef, watch }) {
+  const targets = useRef([]);
+  const seen = useRef(new WeakSet());     // elements already classified
+  const skipped = useRef(new WeakSet());  // elements that were open when first seen
+  const [count, setCount] = useState(0);
+  const [allOpen, setAllOpen] = useState(false);
+
+  useEffect(() => {
+    const root = containerRef.current;
+    if (!root) return undefined;
+
+    // Classify each <details> only the first time we see it, so a manual
+    // "Expand all" followed by an edit doesn't make them look authored-open.
+    const list = [...root.querySelectorAll('details')];
+    list.forEach((d) => {
+      if (seen.current.has(d)) return;
+      seen.current.add(d);
+      if (d.hasAttribute('open')) skipped.current.add(d);
+    });
+    targets.current = list.filter((d) => !skipped.current.has(d));
+    setCount(targets.current.length);
+
+    const sync = () =>
+      setAllOpen(targets.current.length > 0 && targets.current.every((d) => d.open));
+    sync();
+
+    // `toggle` doesn't bubble, so listen in the capture phase
+    root.addEventListener('toggle', sync, true);
+    return () => root.removeEventListener('toggle', sync, true);
+  }, [containerRef, watch]);
+
+  if (count === 0) return null;
+
+  const handleClick = () => {
+    const next = !allOpen;
+    targets.current.forEach((d) => { d.open = next; });
+    setAllOpen(next);
+  };
+
+  return (
+    <button
+      type="button"
+      className="details-toggle"
+      aria-expanded={allOpen}
+      onClick={handleClick}
+    >
+      {allOpen ? 'Collapse all' : 'Expand all'}
+    </button>
+  );
+}
diff --git a/src/components/MermaidDiagram.css b/src/components/MermaidDiagram.css
index a23fcbf..3a64bba 100644
--- a/src/components/MermaidDiagram.css
+++ b/src/components/MermaidDiagram.css
@@ -19,7 +19,10 @@
 .markdown-mermaid__canvas svg {
   display: block;
   max-width: 100%;
+  
+  width: 600px;
   height: auto;
+  
   margin: 0 auto;
 }
 
diff --git a/src/components/MermaidDiagram.jsx b/src/components/MermaidDiagram.jsx
index 6c47ab5..ae831ea 100644
--- a/src/components/MermaidDiagram.jsx
+++ b/src/components/MermaidDiagram.jsx
@@ -1,12 +1,18 @@
-import { useEffect, useId, useState } from 'react';
+import { useCallback, useEffect, useId, useState } from 'react';
+import MermaidLightbox from './MermaidLightbox';
 import './MermaidDiagram.css';
 
 let mermaidInitialized = false;
 
-export default function MermaidDiagram({ chart, title = 'Mermaid diagram' }) {
+/**
+ * width / height (optional): "specified" size in px for the popup's Specified view.
+ */
+export default function MermaidDiagram({ chart, title = 'Mermaid diagram', width, height }) {
   const reactId = useId();
   const diagramId = `codetrove-mermaid-${reactId.replace(/[^a-zA-Z0-9_-]/g, '')}`;
   const [rendered, setRendered] = useState({ svg: '', error: '' });
+  const [open, setOpen] = useState(false);
+  const close = useCallback(() => setOpen(false), []);
 
   useEffect(() => {
     let cancelled = false;
@@ -50,7 +56,27 @@ export default function MermaidDiagram({ chart, title = 'Mermaid diagram' }) {
   return (
     <figure className="markdown-mermaid" aria-label={title}>
       {rendered.svg ? (
-        <div className="markdown-mermaid__canvas" role="img" aria-label={title} dangerouslySetInnerHTML={{ __html: rendered.svg }} />
+        <>
+          <div
+            className="markdown-mermaid__canvas markdown-mermaid__canvas--zoomable"
+            role="button"
+            tabIndex={0}
+            aria-label={`${title} — click to enlarge`}
+            title="Click to enlarge"
+            onClick={() => setOpen(true)}
+            onKeyDown={(e) => (e.key === 'Enter' || e.key === ' ') && (e.preventDefault(), setOpen(true))}
+            dangerouslySetInnerHTML={{ __html: rendered.svg }}
+          />
+          {open && (
+            <MermaidLightbox
+              svg={rendered.svg}
+              title={title}
+              width={width}
+              height={height}
+              onClose={close}
+            />
+          )}
+        </>
       ) : rendered.error ? (
         <div className="markdown-mermaid__fallback" role="status">
           <p>Diagram unavailable; showing its source instead.</p>
@@ -61,4 +87,4 @@ export default function MermaidDiagram({ chart, title = 'Mermaid diagram' }) {
       )}
     </figure>
   );
-}
+}
\ No newline at end of file
diff --git a/src/components/MermaidLightbox.css b/src/components/MermaidLightbox.css
new file mode 100644
index 0000000..d287ed4
--- /dev/null
+++ b/src/components/MermaidLightbox.css
@@ -0,0 +1,143 @@
+/* Override the --mermaid-lightbox-* variables to match your theme. */
+.mermaid-lightbox__backdrop {
+  --ml-surface: var(--mermaid-lightbox-surface, #ffffff);
+  --ml-text: var(--mermaid-lightbox-text, #1f2328);
+  --ml-border: var(--mermaid-lightbox-border, #d0d7de);
+  --ml-accent: var(--mermaid-lightbox-accent, #0969da);
+  --ml-bar-h: 3rem;
+
+  position: fixed;
+  inset: 0;
+  z-index: 1000;
+  display: flex;
+  align-items: center;
+  justify-content: center;
+  padding: 1.5rem;
+  background: rgba(15, 18, 22, 0.72);
+  backdrop-filter: blur(2px);
+}
+
+.mermaid-lightbox {
+  display: flex;
+  flex-direction: column;
+  max-width: 100%;
+  max-height: 100%;
+  min-width: min(100%, 20rem);
+  background: var(--ml-surface);
+  color: var(--ml-text);
+  border: 1px solid var(--ml-border);
+  border-radius: 8px;
+  box-shadow: 0 16px 48px rgba(0, 0, 0, 0.35);
+  overflow: hidden;
+}
+
+/* ---------- toolbar ---------- */
+.mermaid-lightbox__bar {
+  flex: 0 0 auto;
+  display: flex;
+  align-items: center;
+  justify-content: space-between;
+  gap: 1rem;
+  min-height: var(--ml-bar-h);
+  padding: 0.4rem 0.75rem;
+  border-bottom: 1px solid var(--ml-border);
+}
+
+.mermaid-lightbox__meta {
+  font-size: 0.85rem;
+  opacity: 0.75;
+  white-space: nowrap;
+  overflow: hidden;
+  text-overflow: ellipsis;
+}
+
+.mermaid-lightbox__actions {
+  display: flex;
+  align-items: center;
+  gap: 0.5rem;
+  flex-shrink: 0;
+}
+
+.mermaid-lightbox__views {
+  display: inline-flex;
+  border: 1px solid var(--ml-border);
+  border-radius: 6px;
+  overflow: hidden;
+}
+
+.mermaid-lightbox__bar button {
+  font: inherit;
+  font-size: 0.85rem;
+  color: inherit;
+  background: transparent;
+  border: 0;
+  padding: 0.3rem 0.7rem;
+  cursor: pointer;
+}
+
+.mermaid-lightbox__views button + button {
+  border-left: 1px solid var(--ml-border);
+}
+
+.mermaid-lightbox__bar button:hover {
+  background: color-mix(in srgb, var(--ml-accent) 10%, transparent);
+}
+
+.mermaid-lightbox__views button.is-active {
+  background: var(--ml-accent);
+  color: #fff;
+}
+
+.mermaid-lightbox__close {
+  border: 1px solid var(--ml-border) !important;
+  border-radius: 6px;
+  line-height: 1;
+}
+
+.mermaid-lightbox__bar button:focus-visible {
+  outline: 2px solid var(--ml-accent);
+  outline-offset: -2px;
+}
+
+/* ---------- body ---------- */
+.mermaid-lightbox__body {
+  flex: 1 1 auto;
+  min-height: 0;
+  display: flex;
+  overflow: auto;
+  padding: 1rem;
+}
+
+/* margin:auto centers when smaller than the viewport and still scrolls when larger */
+.mermaid-lightbox__canvas {
+  margin: auto;
+  line-height: 0;
+}
+
+.mermaid-lightbox__canvas svg {
+  display: block;
+}
+
+/* Fit: scale the drawing down to the screen (never up past natural size) */
+.mermaid-lightbox__body.is-fit .mermaid-lightbox__canvas svg {
+  max-width: calc(100vw - 5.5rem);
+  max-height: calc(100vh - 5.5rem - var(--ml-bar-h));
+}
+
+/* Specified: exact size from props, only capped to the viewport */
+.mermaid-lightbox__body.is-specified .mermaid-lightbox__canvas svg {
+  max-width: none;
+  max-height: none;
+}
+
+/* Full: natural pixel size, scroll in both directions */
+.mermaid-lightbox__body.is-full .mermaid-lightbox__canvas svg {
+  max-width: none;
+  max-height: none;
+}
+
+@media (max-width: 640px) {
+  .mermaid-lightbox__backdrop { padding: 0.5rem; }
+  .mermaid-lightbox__meta { display: none; }
+  .mermaid-lightbox__bar { justify-content: flex-end; }
+}
diff --git a/src/components/MermaidLightbox.jsx b/src/components/MermaidLightbox.jsx
new file mode 100644
index 0000000..79eb998
--- /dev/null
+++ b/src/components/MermaidLightbox.jsx
@@ -0,0 +1,121 @@
+import { useEffect, useMemo, useState } from 'react';
+import { createPortal } from 'react-dom';
+import './MermaidLightbox.css';
+
+const toPx = (v) => {
+  const n = parseFloat(v);
+  return Number.isFinite(n) && n > 0 ? n : 0;
+};
+
+/** Read the natural size of a Mermaid SVG from its viewBox (fallback: width/height attrs). */
+function readNaturalSize(svgMarkup) {
+  try {
+    const doc = new DOMParser().parseFromString(svgMarkup, 'image/svg+xml');
+    const el = doc.documentElement;
+    if (!el || doc.querySelector('parsererror')) return { w: 0, h: 0 };
+    const vb = (el.getAttribute('viewBox') || '').split(/[\s,]+/).map(Number);
+    if (vb.length === 4 && vb[2] > 0 && vb[3] > 0) return { w: Math.round(vb[2]), h: Math.round(vb[3]) };
+    return { w: Math.round(toPx(el.getAttribute('width'))), h: Math.round(toPx(el.getAttribute('height'))) };
+  } catch {
+    return { w: 0, h: 0 };
+  }
+}
+
+/** Rewrite the root <svg> so it renders at an exact pixel size (Mermaid emits width="100%" + max-width). */
+function sizeSvg(svgMarkup, w, h) {
+  if (!w || !h) return svgMarkup;
+  try {
+    const doc = new DOMParser().parseFromString(svgMarkup, 'image/svg+xml');
+    const el = doc.documentElement;
+    if (!el || doc.querySelector('parsererror')) return svgMarkup;
+    el.removeAttribute('width');
+    el.removeAttribute('height');
+    el.setAttribute('style', `width:${w}px;height:${h}px`);
+    return new XMLSerializer().serializeToString(el);
+  } catch {
+    return svgMarkup;
+  }
+}
+
+/**
+ * Popup viewer for a rendered Mermaid diagram.
+ *
+ * Props
+ *  - svg:    the SVG markup returned by mermaid.render()
+ *  - title:  accessible label
+ *  - width / height: optional "specified" size in px (number or "480px"). Enables the "Specified" view.
+ *  - onClose: called when the popup should close
+ *
+ * Views: Fit (scaled down to the screen), Specified (if given), Full size (natural size, scrollable).
+ */
+export default function MermaidLightbox({ svg, title = 'Mermaid diagram', width, height, onClose }) {
+  const natural = useMemo(() => readNaturalSize(svg), [svg]);
+
+  // Resolve the specified size, deriving the missing side from the natural aspect ratio.
+  const specified = useMemo(() => {
+    let w = toPx(width);
+    let h = toPx(height);
+    if (!w && !h) return null;
+    const ratio = natural.w && natural.h ? natural.w / natural.h : 0;
+    if (!w && ratio) w = Math.round(h * ratio);
+    if (!h && ratio) h = Math.round(w / ratio);
+    return w && h ? { w, h } : null;
+  }, [width, height, natural]);
+
+  const [mode, setMode] = useState(specified ? 'specified' : 'fit');
+
+  // Esc to close + lock page scroll while open
+  useEffect(() => {
+    const onKey = (e) => e.key === 'Escape' && onClose();
+    const prevOverflow = document.body.style.overflow;
+    document.body.style.overflow = 'hidden';
+    document.addEventListener('keydown', onKey);
+    return () => {
+      document.body.style.overflow = prevOverflow;
+      document.removeEventListener('keydown', onKey);
+    };
+  }, [onClose]);
+
+  const markup = useMemo(() => {
+    if (mode === 'specified' && specified) return sizeSvg(svg, specified.w, specified.h);
+    return sizeSvg(svg, natural.w, natural.h); // fit + full both start from natural size; CSS caps fit
+  }, [mode, svg, natural, specified]);
+
+  const naturalLabel = natural.w ? `${natural.w} × ${natural.h}px` : 'unknown';
+  const views = [
+    { id: 'fit', label: 'Fit to screen' },
+    ...(specified ? [{ id: 'specified', label: `Specified (${specified.w} × ${specified.h})` }] : []),
+    { id: 'full', label: 'Full size' },
+  ];
+
+  return createPortal(
+    <div className="mermaid-lightbox__backdrop" onClick={onClose} role="dialog" aria-modal="true" aria-label={title}>
+      <div className="mermaid-lightbox" onClick={(e) => e.stopPropagation()}>
+        <div className="mermaid-lightbox__bar">
+          <span className="mermaid-lightbox__meta">Diagram · Natural: {naturalLabel}</span>
+          <div className="mermaid-lightbox__actions">
+            <div className="mermaid-lightbox__views" role="group" aria-label="View size">
+              {views.map((v) => (
+                <button
+                  key={v.id}
+                  type="button"
+                  className={mode === v.id ? 'is-active' : ''}
+                  aria-pressed={mode === v.id}
+                  onClick={() => setMode(v.id)}
+                >
+                  {v.label}
+                </button>
+              ))}
+            </div>
+            <button type="button" className="mermaid-lightbox__close" onClick={onClose} aria-label="Close">✕</button>
+          </div>
+        </div>
+
+        <div className={`mermaid-lightbox__body is-${mode}`}>
+          <div className="mermaid-lightbox__canvas" dangerouslySetInnerHTML={{ __html: markup }} />
+        </div>
+      </div>
+    </div>,
+    document.body
+  );
+}
diff --git a/src/data/topics/messaging/kafka/content.md b/src/data/topics/messaging/kafka/content.md
index 6fd4cfd..c51c54a 100644
--- a/src/data/topics/messaging/kafka/content.md
+++ b/src/data/topics/messaging/kafka/content.md
@@ -14,7 +14,7 @@ Start with the [Kafka architecture page](#/content/tree/messaging/kafka/architec
 
 ```mermaid
 flowchart LR
-  Source[Order API] -->|OrderCreated, key = orderId| Producer[Kafka producer]
+  Source[Order API] -->|OrderCreated,<br/>key = orderId| Producer[Kafka producer]
   Producer --> Topic[orders topic]
   Topic --> P0[Partition 0: ordered log]
   Topic --> P1[Partition 1: ordered log]
diff --git a/src/pages/admin/NewTopicPage.jsx b/src/pages/admin/NewTopicPage.jsx
index 0bd7321..9c4debe 100644
--- a/src/pages/admin/NewTopicPage.jsx
+++ b/src/pages/admin/NewTopicPage.jsx
@@ -23,7 +23,7 @@
  * filesystem access, running locally on your own machine.
  */
 
-import { useMemo, useState } from 'react';
+import { useMemo, useState, useRef } from 'react';
 import { useNavigate } from 'react-router-dom';
 import { CATEGORIES } from '../../data/topics/index.js';
 import { useAuth } from '../../context/AuthContext.jsx';
@@ -35,6 +35,8 @@ import {
   downloadTextFile,
 } from '../../utils/topicCodegen.js';
 import { paths } from '../../routes/routes.config.js';
+import MarkdownContent from '../../components/MarkdownContent.jsx';
+import DetailsToggleButton from '../../components/DetailsToggleButton.jsx';
 import '../content/ContentPages.css';
 import './NewTopicPage.css';
 
@@ -64,6 +66,9 @@ export default function NewTopicPage() {
   const [draftStatus, setDraftStatus] = useState(null); // { type: 'success'|'error', message }
   const [savingDraft, setSavingDraft] = useState(false);
 
+  // Wraps the rendered markdown preview; DetailsToggleButton looks for <details> inside it.
+  const previewBodyRef = useRef(null);
+
   const isNewCategory = categoryMode === NEW_CATEGORY_VALUE;
 
   function handleTitleChange(event) {
@@ -119,8 +124,8 @@ export default function NewTopicPage() {
         body: JSON.stringify(buildPayload()),
       });
       if (!res.ok) {
-        const body = await res.json().catch(() => ({}));
-        throw new Error(body.error || `Server responded with ${res.status}`);
+        const errorBody = await res.json().catch(() => ({})); // was `body`, which shadowed the state variable
+        throw new Error(errorBody.error || `Server responded with ${res.status}`);
       }
       await res.json();
       navigate(paths.drafts());
@@ -279,11 +284,23 @@ export default function NewTopicPage() {
             <p className="content-page__breadcrumb">
               {isNewCategory ? newCategoryLabel || 'new-category' : categoryMode}
             </p>
-            <h1>{title || 'Untitled page'}</h1>
+
+            <div className="content-page__header">
+              <h1>{title || 'Untitled page'}</h1>
+              <DetailsToggleButton containerRef={previewBodyRef} watch={body} />
+            </div>
+
             <div className="content-page__tags">
               {tagList.map((tag) => <span key={tag} className="content-page__tag">{tag}</span>)}
             </div>
-            <pre className="content-page__body">{body || 'Body preview appears here as you type…'}</pre>
+
+            {/* Real markdown render (same as TopicPage) so <details> exist in the DOM.
+                A <pre> only shows raw text, so the toggle could never find anything. */}
+            <div ref={previewBodyRef} className="content-page__markdown">
+              {body.trim()
+                ? <MarkdownContent>{body}</MarkdownContent>
+                : <p className="markdown-p">Body preview appears here as you type…</p>}
+            </div>
           </article>
         </aside>
       </div>
diff --git a/src/pages/content/TopicPage.jsx b/src/pages/content/TopicPage.jsx
index 65c0fcd..b3750c0 100644
--- a/src/pages/content/TopicPage.jsx
+++ b/src/pages/content/TopicPage.jsx
@@ -9,7 +9,7 @@
  * including plain "viewer" - see the roles table in README.md).
  */
 
-import { useEffect, useState } from 'react';
+import { useEffect, useState, useRef } from 'react';
 import { useParams, Link } from 'react-router-dom';
 import { getTopic, getCategory } from '../../data/topics/index.js';
 import { getDocumentationRoute } from '../../data/topics/navigation.js';
@@ -20,6 +20,7 @@ import { paths } from '../../routes/routes.config.js';
 import { useAuth } from '../../context/AuthContext.jsx';
 import MarkdownContent from '../../components/MarkdownContent.jsx';
 import ContentBreadcrumbs from '../../components/ContentBreadcrumbs.jsx';
+import DetailsToggleButton from '../../components/DetailsToggleButton.jsx';
 import './ContentPages.css';
 
 function findNavigationDescendant(parent, label) {
@@ -43,6 +44,8 @@ export default function TopicPage() {
   const { categoryKey, topicSlug, sectionKey, subtopicSlug, pageSlug } = useParams();
   const { user } = useAuth();
   const [content, setContent] = useState('');
+  // Hooks must run on every render, so this lives above the early return below.
+  const contentRef = useRef(null);
 
   const nestedRoute = sectionKey
     ? getDocumentationRoute(sectionKey, topicSlug, subtopicSlug, pageSlug)
@@ -126,11 +129,18 @@ export default function TopicPage() {
         { label: legacyCategory?.label || categoryKey, to: paths.category(categoryKey), path: categoryKey },
       ];
 
+  // New element per page so a <details> the reader opened never carries over to the next topic.
+  const routeKey = [categoryKey, sectionKey, topicSlug, subtopicSlug, pageSlug].join('/');
+
   return (
     <article className="content-page">
       <ContentBreadcrumbs items={breadcrumbItems} />
 
-      <h1>{title}</h1>
+      <div className="content-page__header">
+        <h1>{title || 'Untitled page'}</h1>
+        {/* Hidden automatically when the page has no collapsed <details>, or while locked */}
+        <DetailsToggleButton containerRef={contentRef} watch={isLocked ? '' : content} />
+      </div>
 
       {tags.length > 0 && (
         <div className="content-page__tags">
@@ -149,7 +159,9 @@ export default function TopicPage() {
           </div>
         </div>
       ) : (
-        <MarkdownContent>{content}</MarkdownContent>
+        <div key={routeKey} ref={contentRef} className="content-page__markdown">
+          <MarkdownContent>{content}</MarkdownContent>
+        </div>
       )}
 
       {legacyTopic?.gifUrl && !isLocked && (
@@ -163,4 +175,4 @@ export default function TopicPage() {
       )}
     </article>
   );
-}
+}
\ No newline at end of file

```