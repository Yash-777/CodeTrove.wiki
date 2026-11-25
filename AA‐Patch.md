
`$ git diff -- . ':(exclude)*.svg' ':(exclude)*.patch' > D://svg-image-lightbox.patch`

````md
diff --git a/src/components/MarkdownContent.css b/src/components/MarkdownContent.css
index a547f3a..ed4f6ab 100644
--- a/src/components/MarkdownContent.css
+++ b/src/components/MarkdownContent.css
@@ -29,8 +29,19 @@
 
 .markdown-p { font-size: 1rem; line-height: 1.6; margin: 0.75rem 0; color: var(--color-text-primary); }
 .markdown-ul,
-.markdown-ol { margin: 1rem 0; padding-left: 2rem; }
-.markdown-li { margin: 0.5rem 0; line-height: 1.6; color: var(--color-text-primary); }
+.markdown-ol { 
+  /* margin: 1rem 0; padding-left: 2rem; */
+  background: var(--tint);
+  border-radius: 8px;
+  padding: 12px 18px 12px 36px;
+  margin: 0;
+}
+/* ---------- list items ---------- */
+.markdown-li {
+  margin: 0.4rem 0;
+  line-height: 1.3;
+  color: var(--color-text-primary);
+}
 
 .markdown-li input[type='checkbox'] {
   margin: 0 0.45rem 0 0;
@@ -61,7 +72,8 @@
   padding: 0.2rem 0.4rem;
   border-radius: 3px;
   font-family: 'Monaco', 'Courier New', monospace;
-  font-size: 0.9em;
+  font-size: 0.88em;
+
 }
 
 .markdown-image {
@@ -106,9 +118,78 @@
   color: var(--color-text-secondary);
 }
 
-.markdown-details { margin: 1rem 0; padding: 0.75rem 1rem; border: 1px solid var(--color-border); border-radius: 8px; color: var(--color-text-primary); }
+/* .markdown-details { margin: 1rem 0; padding: 0.75rem 1rem; border: 1px solid var(--color-border); border-radius: 8px; color: var(--color-text-primary); }
 .markdown-summary { cursor: pointer; font-weight: 600; }
-.markdown-details[open] > .markdown-summary { margin-bottom: 0.75rem; }
+.markdown-details[open] > .markdown-summary { margin-bottom: 0.75rem; } */
+
+/* ---------- details block ---------- */
+.markdown-details {
+  margin: 0.5rem 0;
+  padding: 0.75rem 1rem;
+  border: 1px solid var(--color-border);
+  border-radius: 8px;
+  color: var(--color-text-primary);
+}
+/* ---------- question row ---------- */
+.markdown-summary {
+  display: flex;
+  gap: 10px;
+  cursor: pointer;
+  list-style: none;
+  font-weight: 600;
+  line-height: 1.4;
+}
+
+.markdown-summary::-webkit-details-marker {
+  display: none;
+}
+
+.markdown-summary::before {
+  content: "+";
+  flex: none;
+  width: 1ch;
+  font-weight: 700;
+  color: var(--accent);
+}
+
+.markdown-details[open] > .markdown-summary::before {
+  content: "\2212"; /* minus sign */
+}
+
+.markdown-details[open] > .markdown-summary {
+  padding-bottom: 0.5rem;
+  border-bottom: 1px solid var(--line);
+}
+
+.markdown-summary:focus-visible {
+  outline: 2px solid var(--accent);
+  outline-offset: 2px;
+}
+
+/* ---------- answer area ---------- */
+.markdown-summary-line {
+  padding: 4px 0 0;
+}
+
+.markdown-summary-line p {
+  margin: 9px 0;
+}
+
+.markdown-summary-line ul,
+.markdown-summary-line ol {
+  margin: 8px 0;
+  padding-left: 22px;
+}
+
+.markdown-summary-line code {
+  padding: 1px 5px;
+  border-radius: 4px;
+  font-size: 0.88em;
+  background: var(--code);
+}
+
+details[open]>summary::before{content:"\2212"}
+details[open]>summary{border-bottom:1px solid var(--line)}
 
 [data-theme='dark'] .markdown-inline-code { background-color: rgba(255, 255, 255, 0.1); }
 /* [data-theme='dark'] .markdown-th { background-color: rgba(255, 255, 255, 0.1); }
@@ -176,15 +257,19 @@
 }
 
 /* ---------- Word-style tables (defaults come from :root) ---------- */
-:root {
-  --tbl-color: #4472c4;
-  --tbl-head-text: #ffffff;
+:root { /* src\index.css */
+  --tbl-color: #6793e1;
+  --tbl-head-text: #000000;
+  /* --tbl-color: #4472c4; */
+  /* --tbl-head-text: #ffffff; */
 }
+
 /* Optional per-table override via wrapper div (still works, no longer required) */
 .md-table-orange { --tbl-color: #ed7d31; }
 .md-table-gray   { --tbl-color: #7f7f7f; }
 .md-table-gold   { --tbl-color: #ffc000; --tbl-head-text: #1f1f1f; }
 .md-table-blue   { --tbl-color: #4472c4; }
+.md-table-blue-light   { --tbl-color: #6793e1; }
 .md-table-green  { --tbl-color: #70ad47; }
 
 .markdown-table {
@@ -199,7 +284,7 @@
   padding: 0.2rem 0.3rem;  /* padding: 0.6rem 0.75rem;  */
   /* text-align: left; */
   vertical-align: top;
-  border: 2px solid var(--tbl-line); /* border: 1px solid var(--tbl-line); */
+  border: 1.5px solid var(--tbl-line); /* border: 1px solid var(--tbl-line); */
 }
 
 .markdown-th {
@@ -215,3 +300,5 @@
 
 /* HTML tables that put the header <tr> inside <tbody>: don't tint it */
 .markdown-tbody .markdown-tr:has(> .markdown-th) { background: transparent; }
+
+/* code{background:var(--code);padding:1px 5px;border-radius:4px;font-size:.88em} markdown-inline-code */
\ No newline at end of file
diff --git a/src/components/MarkdownContent.jsx b/src/components/MarkdownContent.jsx
index c7c9f29..3bc6066 100644
--- a/src/components/MarkdownContent.jsx
+++ b/src/components/MarkdownContent.jsx
@@ -340,11 +340,39 @@ export default function MarkdownContent({ children }) {
             </blockquote>
           );
         },
-        details: ({ node, ...props }) => <details className="markdown-details" {...props} />,
-        summary: ({ node, ...props }) => <summary className="markdown-summary" {...props} />,
+        // details: ({ node, ...props }) => <details className="markdown-details" {...props} />,
+        // summary: ({ node, ...props }) => <summary className="markdown-summary" {...props} />,
+        details: Details,
+        summary: Summary,
       }}
     >
       {children}
     </ReactMarkdown>
   );
 }
+
+import React from "react";
+// import rehypeRaw from "rehype-raw";
+// import remarkGfm from "remark-gfm";
+const Summary = ({ node, ...props }) => (
+  <summary className="markdown-summary" {...props} />
+);
+
+const Details = ({ node, children, ...props }) => {
+  const items = React.Children.toArray(children);
+
+  // find the <summary> element
+  const isSummary = (child) =>
+    React.isValidElement(child) &&
+    (child.type === Summary || child.props?.node?.tagName === "summary");
+
+  const summary = items.find(isSummary);
+  const rest = items.filter((child) => !isSummary(child));
+
+  return (
+    <details className="markdown-details" {...props}>
+      {summary}
+      <div className="markdown-summary-line"/>{rest}
+    </details>
+  );
+};
\ No newline at end of file
diff --git a/src/index.css b/src/index.css
index 32603a8..7601951 100644
--- a/src/index.css
+++ b/src/index.css
@@ -18,13 +18,42 @@
   --color-accent: #ff6a3d;       /* warm coral - the one deliberate highlight color */
   --color-accent-soft: #ffe4d9;
 
+  --color-bg-secondary: #eef0f4;  /* secondary background for code blocks, etc. */
+  --color-bg-tertiary: #f0f1f5;   /* tertiary background for code blocks, etc. */
+
   --font-sans: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
   --font-mono: "SFMono-Regular", Consolas, "Liberation Mono", Menlo, monospace;
 
   --sidebar-width: 260px;
   --sidebar-width-collapsed: 64px;
+
+  /* ---------- Word-style tables ---------- */
+  --tbl-color: #6793e1;
+  --tbl-head-text: #000000;
+
+  /* ---------- details block ---------- */
+  /* --color-border: #d9dee7;  --color-text-primary: #1d2330; */
+  --line: #d9dee7;
+  --accent: #1f5fd1;
+  --tint: #eaf1fd;
+  --code: #eef0f4;
 }
 
+/* Dark theme: same variable names, different values - every
+   component that reads var(--color-bg) etc. switches automatically.
+   Applied by ThemeContext.jsx setting data-theme="dark" on <html>.
+@media (prefers-color-scheme: dark) {
+  :root {
+    --color-border: #2e3441;
+    --color-text-primary: #e6e9ef;
+    --line: #2e3441;
+    --accent: #7aa7ff;
+    --tint: #1d2740;
+    --code: #262b36;
+  }
+}
+*/
+
 /* Dark theme: same variable names, different values - every
    component that reads var(--color-bg) etc. switches automatically.
    Applied by ThemeContext.jsx setting data-theme="dark" on <html>. */
@@ -37,6 +66,11 @@
   --color-muted: #9aa0ae;
   --color-accent: #ff8a63;
   --color-accent-soft: #3a2620;
+
+  --line: #2e3441;
+  --accent: #7aa7ff;
+  --tint: #1d2740;
+  --code: #262b36;
 }
 
 * {
diff --git a/src/utils/tableTheme.js b/src/utils/tableTheme.js
index fe9ad6d..bc1c753 100644
--- a/src/utils/tableTheme.js
+++ b/src/utils/tableTheme.js
@@ -1,43 +1,44 @@
-const KEY = 'codetrove.tableTheme';
-
-export const TABLE_PRESETS = [
-  { name: 'Blue',   color: '#4472c4' },
-  { name: 'Orange', color: '#ed7d31' },
-  { name: 'Gray',   color: '#7f7f7f' },
-  { name: 'Gold',   color: '#ffc000' },
-  { name: 'Green',  color: '#70ad47' },
-];
-
-export const DEFAULT_TABLE_COLOR = TABLE_PRESETS[0].color;
-
-// Pick black or white header text for readable contrast
-function headText(hex) {
-  const n = parseInt(hex.slice(1), 16);
-  const [r, g, b] = [(n >> 16) & 255, (n >> 8) & 255, n & 255];
-  return (0.299 * r + 0.587 * g + 0.114 * b) > 160 ? '#1f1f1f' : '#ffffff';
-}
-
-export function applyTableColor(hex) {
-  const root = document.documentElement.style;
-  root.setProperty('--tbl-color', hex);
-  root.setProperty('--tbl-head-text', headText(hex));
-}
-
-export function getSavedTableColor() {
-  try { return localStorage.getItem(KEY) || DEFAULT_TABLE_COLOR; }
-  catch { return DEFAULT_TABLE_COLOR; }
-}
-
-export function saveTableColor(hex) {
-  try { localStorage.setItem(KEY, hex); } catch { /* ignore */ }
-  applyTableColor(hex);
-}
-
-export function resetTableColor() {
-  try { localStorage.removeItem(KEY); } catch { /* ignore */ }
-  applyTableColor(DEFAULT_TABLE_COLOR);
-}
-
-export function initTableTheme() {
-  applyTableColor(getSavedTableColor());
-}
\ No newline at end of file
+const KEY = 'codetrove.tableTheme';
+
+export const TABLE_PRESETS = [
+  { name: 'Blue',   color: '#4472c4' },
+  { name: 'Light Blue',   color: '#6793e1' },
+  { name: 'Orange', color: '#ed7d31' },
+  { name: 'Gray',   color: '#7f7f7f' },
+  { name: 'Gold',   color: '#ffc000' },
+  { name: 'Green',  color: '#70ad47' },
+];
+
+export const DEFAULT_TABLE_COLOR = TABLE_PRESETS[1].color;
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
```