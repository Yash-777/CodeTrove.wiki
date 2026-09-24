Created a new Text category and moved Character Counter tool there; added Diffchecker, Text-Compare, and Beyond Compare links.

On the source system (🖥️ local)
```bash
# 1. Include brand-new (untracked) files, otherwise they are silently skipped
git add -N .

$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   src/App.jsx
        modified:   src/data/topics/index.js
        new file:   src/pages/build/CharacterCounterPage.css
        new file:   src/pages/build/CharacterCounterPage.jsx

no changes added to commit (use "git add" and/or "git commit -a")

# 2. Write all uncommitted changes to one patch file
$ git diff HEAD --binary > D:/Text_category.patch
```
Quick check of what's inside:
```bash
$ git apply --stat D:/Text_category.patch
 src/App.jsx                              |    2 +
 src/data/topics/index.js                 |   13 +++++
 src/pages/build/CharacterCounterPage.css |   13 +++++
 src/pages/build/CharacterCounterPage.jsx |   71 ++++++++++++++++++++++++++++++
 4 files changed, 99 insertions(+)
```
On the other system (🖥️ local, then 🔁 push)
```bash
# 1. Get onto the same branch, up to date
git fetch
git switch <your-branch>
git pull

# 2. Dry run: verify the patch applies cleanly (changes nothing)
# git diff HEAD --binary > ../my-branch-changes.patch
git apply --check D:/Text_category.patch

# 3. Apply it (working directory only, no commit created)
git apply D:/Text_category.patch

# 4. Review, then commit and push
git status
git diff
git add .
git commit -m "your message"
git push
```


---

Added a new Character Counter tool page, CSS, route, and registered it in JavaScript tools.

Files `added/changed`:

 * `CharacterCounterPage.jsx` — new tool UI and stats logic
 * `CharacterCounterPage.css` — styles
 * `App.jsx` — route registered at `/build/tools/character-counter`
 * `index.js` — added tool entry to JavaScript category

Provided REF to copilot AI:
 * https://wordcounter.net/character-count
 * https://charactercounter.com/

Text_category.patch

```patch
diff --git a/src/App.jsx b/src/App.jsx
index cdfcf55..5af9862 100644
--- a/src/App.jsx
+++ b/src/App.jsx
@@ -10,6 +10,7 @@ import UsersPage from './pages/admin/UsersPage.jsx';
 import CompilerPage from './pages/build/CompilerPage.jsx';
 import ToolsPage from './pages/build/ToolsPage.jsx';
 import JwtToolPage from './pages/build/JwtToolPage.jsx';
+import CharacterCounterPage from './pages/build/CharacterCounterPage.jsx';
 import ProjectsPage from './pages/build/ProjectsPage.jsx';
 import ProfilePage from './pages/store/ProfilePage.jsx';
 import ResumePage from './pages/store/ResumePage.jsx';
@@ -38,6 +39,7 @@ export default function App() {
           <Route path="/build/compiler" element={<CompilerPage />} />
           <Route path="/build/tools" element={<ToolsPage />} />
           <Route path="/build/tools/jwt-tool" element={<JwtToolPage />} />
+          <Route path="/build/tools/character-counter" element={<CharacterCounterPage />} />
           <Route path="/build/projects" element={<RequireRole allow={ANY_LOGGED_IN}><ProjectsPage /></RequireRole>} />
 
           <Route path="/store/profile" element={<RequireRole allow={ANY_LOGGED_IN}><ProfilePage /></RequireRole>} />
diff --git a/src/data/topics/index.js b/src/data/topics/index.js
index 2da9f9d..7f5e4ce 100644
--- a/src/data/topics/index.js
+++ b/src/data/topics/index.js
@@ -69,6 +69,19 @@ export const CATEGORIES = [
       { name: 'JS/JSON Validator', description: 'Catch syntax errors before you run the code.', internalTool: 'json-formatter', externalUrl: null },
     ],
   },
+  {
+    key: 'text',
+    label: 'Text',
+    color: '#10B981',
+    codeLang: 'text',
+    topics: [],
+    tools: [
+      { name: 'Character Counter', description: 'Count characters, words, lines and common platform limits.', internalTool: 'character-counter', externalUrl: null },
+      { name: 'Compare — Diffchecker', description: 'Compare text or files in a new tab.', internalTool: null, externalUrl: 'https://www.diffchecker.com/' },
+      { name: 'Compare — Text-Compare', description: 'Quick online text comparison.', internalTool: null, externalUrl: 'https://text-compare.com/' },
+      { name: 'Beyond Compare', description: 'Powerful local file comparison tool (heavy files).', internalTool: null, externalUrl: 'https://www.scootersoftware.com/' },
+    ],
+  },
   {
     key: 'nodejs',
     label: 'Node.js',
diff --git a/src/pages/build/CharacterCounterPage.css b/src/pages/build/CharacterCounterPage.css
new file mode 100644
index 0000000..648f2ef
--- /dev/null
+++ b/src/pages/build/CharacterCounterPage.css
@@ -0,0 +1,13 @@
+.cc-page{min-height:calc(100vh - 80px);padding:22px 24px 34px;background:var(--color-bg);color:var(--color-text)}
+.cc-intro{max-width:980px;margin:0 auto 18px}.cc-kicker{font-size:.72rem;letter-spacing:.12em;text-transform:uppercase;color:var(--color-muted);font-weight:700}.cc-intro h1{font-size:2rem;margin:6px 0 6px}.cc-intro p{color:var(--color-muted);max-width:70ch}
+.cc-workspace{max-width:1180px;margin:0 auto;display:grid;grid-template-columns:1fr 320px;gap:20px}
+.cc-main{min-width:0}
+.cc-checkbox{display:inline-block;margin-bottom:10px;color:var(--color-muted)}
+.cc-input{width:100%;min-height:320px;font:.92rem/1.6 var(--font-mono);border:1px solid var(--color-border);border-radius:8px;background:var(--color-paper);color:var(--color-text);padding:12px;outline:none}
+.cc-side{position:relative}
+.cc-stats{width:100%;border-collapse:collapse;margin-bottom:16px}
+.cc-stats td{padding:8px 10px;border:1px solid var(--color-border);background:var(--color-paper)}
+.cc-limits h3{margin:0 0 8px}
+.cc-limits table{width:100%;border-collapse:collapse}
+.cc-limits td{padding:6px 8px;border:1px solid var(--color-border);background:var(--color-paper)}
+@media(max-width:880px){.cc-workspace{grid-template-columns:1fr;gap:18px}.cc-side{order:2}}
diff --git a/src/pages/build/CharacterCounterPage.jsx b/src/pages/build/CharacterCounterPage.jsx
new file mode 100644
index 0000000..a13f4f1
--- /dev/null
+++ b/src/pages/build/CharacterCounterPage.jsx
@@ -0,0 +1,71 @@
+import { useMemo, useState } from 'react';
+import './CharacterCounterPage.css';
+
+function countStats(text, includeSpaces) {
+  const characters = includeSpaces ? text.length : text.replace(/\s/g, '').length;
+  const words = text.trim() ? text.trim().split(/\s+/).length : 0;
+  const sentences = (text.match(/[.!?]+/g) || []).length;
+  const paragraphs = text.trim() ? text.split(/\n\s*\n/).length : 0;
+  const lines = text.split(/\n/).length;
+  const spaces = (text.match(/ /g) || []).length + (text.match(/\t/g) || []).length;
+  const charsWithoutSpaces = text.replace(/\s/g, '').length;
+  const emojis = (text.match(/\p{Extended_Pictographic}/gu) || []).length;
+  const symbols = (text.match(/[^\p{L}\p{N}\s\p{Extended_Pictographic}]/gu) || []).length;
+  const numbers = (text.match(/\d/g) || []).length;
+  return { characters, words, sentences, paragraphs, lines, spaces, charsWithoutSpaces, emojis, symbols, numbers };
+}
+
+export default function CharacterCounterPage() {
+  const [text, setText] = useState('');
+  const [includeSpaces, setIncludeSpaces] = useState(true);
+
+  const stats = useMemo(() => countStats(text, includeSpaces), [text, includeSpaces]);
+
+  return (
+    <div className="cc-page">
+      <header className="cc-intro">
+        <div className="cc-kicker">Build / Tools / Character Counter</div>
+        <h1>Character Counter</h1>
+        <p>Use this free character counter to count characters, words, spaces, and more. Type or paste text below, and the counts update automatically.</p>
+      </header>
+
+      <div className="cc-workspace">
+        <main className="cc-main">
+          <label className="cc-checkbox"><input type="checkbox" checked={includeSpaces} onChange={(e) => setIncludeSpaces(e.target.checked)} /> Include spaces in character count</label>
+          <textarea className="cc-input" value={text} onChange={(e) => setText(e.target.value)} placeholder="Paste the text to count" spellCheck="false" />
+        </main>
+        <aside className="cc-side">
+          <table className="cc-stats">
+            <tbody>
+              <tr><td>Characters</td><td>{stats.characters}</td></tr>
+              <tr><td>Words</td><td>{stats.words}</td></tr>
+              <tr><td>Sentences</td><td>{stats.sentences}</td></tr>
+              <tr><td>Paragraphs</td><td>{stats.paragraphs}</td></tr>
+              <tr><td>Lines</td><td>{stats.lines}</td></tr>
+              <tr><td>Spaces</td><td>{stats.spaces}</td></tr>
+              <tr><td>Characters Without Spaces</td><td>{stats.charsWithoutSpaces}</td></tr>
+              <tr><td>Emojis</td><td>{stats.emojis}</td></tr>
+              <tr><td>Symbols</td><td>{stats.symbols}</td></tr>
+              <tr><td>Numbers</td><td>{stats.numbers}</td></tr>
+            </tbody>
+          </table>
+
+          <section className="cc-limits">
+            <h3>Common Character Limits</h3>
+            <table>
+              <tbody>
+                <tr><td>X/Twitter post</td><td>280</td></tr>
+                <tr><td>Instagram caption</td><td>2200</td></tr>
+                <tr><td>LinkedIn post</td><td>3000</td></tr>
+                <tr><td>YouTube title</td><td>100</td></tr>
+                <tr><td>YouTube description</td><td>5000</td></tr>
+                <tr><td>Text Message (SMS)</td><td>160</td></tr>
+                <tr><td>Meta description</td><td>About 150–160</td></tr>
+              </tbody>
+            </table>
+          </section>
+        </aside>
+      </div>
+    </div>
+  );
+}

```