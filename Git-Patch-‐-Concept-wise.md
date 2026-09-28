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



Git Patch: https://chatgpt.com/c/6ab8c415-6580-83e9-ac31-49b75b850895
```bash
CodeTrove (feat/documentation-sidebar-navigation)
$ git apply --stat C:/Yashwanth/codetrove-documentation-navigation-v2.patch
 src/App.jsx                     |    2
 src/data/topics/navigation.js   |  201 +++++++++++++++++++++++++++
 src/layout/Sidebar.css          |  149 ++++++++++++++++++++
 src/layout/Sidebar.jsx          |  287 ++++++++++++++++++++++++++++-----------
 src/pages/content/TopicPage.jsx |   85 ++++++++----
 src/routes/routes.config.js     |    3
 6 files changed, 625 insertions(+), 102 deletions(-)

CodeTrove (feat/documentation-sidebar-navigation)
$ git apply C:/Yashwanth/codetrove-documentation-navigation-v2.patch
```

```patch
diff --git a/src/App.jsx b/src/App.jsx
index 5af9862..50ea3e5 100644
--- a/src/App.jsx
+++ b/src/App.jsx
@@ -32,6 +32,8 @@ export default function App() {
           <Route path="/" element={<Dashboard />} />
           <Route path="/content/:categoryKey" element={<CategoryPage />} />
           <Route path="/content/:categoryKey/:topicSlug" element={<TopicPage />} />
+          <Route path="/content/:sectionKey/:topicSlug/:subtopicSlug" element={<TopicPage />} />
+          <Route path="/content/:sectionKey/:topicSlug/:subtopicSlug/:pageSlug" element={<TopicPage />} />
           <Route path="/learn/practice" element={<PracticePage />} />
           <Route path="/create-page" element={<RequireRole allow={['admin', 'editor']}><NewTopicPage /></RequireRole>} />
           <Route path="/drafts" element={<RequireRole allow={['admin', 'editor']}><DraftsPage /></RequireRole>} />
diff --git a/src/data/topics/navigation.js b/src/data/topics/navigation.js
new file mode 100644
index 0000000..90f2d35
--- /dev/null
+++ b/src/data/topics/navigation.js
@@ -0,0 +1,201 @@
+/**
+ * src/data/topics/navigation.js
+ * ------------------------------------------------------------------
+ * Metadata-driven documentation navigation.
+ *
+ * Shape:
+ *   Section -> Topic -> Subtopic -> Page
+ *
+ * Existing topic content remains owned by the category files. This
+ * file describes how that content is grouped and displayed.
+ */
+
+import { CATEGORIES } from './index.js';
+
+function pagesFromCategory(categoryKey) {
+  const category = CATEGORIES.find((item) => item.key === categoryKey);
+  return (category?.topics ?? []).map((topic) => ({
+    key: topic.slug,
+    title: topic.title,
+    summary: topic.summary,
+    keywords: topic.tags ?? [],
+    categoryKey,
+    topicSlug: topic.slug,
+    contentKey: `${categoryKey}/${topic.slug}`,
+  }));
+}
+
+const javaPages = pagesFromCategory('java');
+
+function page(key, title, keywords = [], contentKey = null, summary = '') {
+  return { key, title, summary, keywords, contentKey };
+}
+
+function subtopic(key, title, pages = [], keywords = []) {
+  return { key, title, keywords, pages };
+}
+
+function topic(key, title, subtopics = [], pages = [], keywords = []) {
+  return { key, title, keywords, subtopics, pages };
+}
+
+function legacyTopic(categoryKey, topicKey, title, keywords = []) {
+  return topic(topicKey, title, [], pagesFromCategory(categoryKey), keywords);
+}
+
+export const DOCUMENTATION_NAVIGATION = [
+  {
+    key: 'languages',
+    title: 'Languages',
+    topics: [
+      topic(
+        'java',
+        'Java',
+        [
+          subtopic('object-oriented-programming', 'Object-Oriented Programming (OOP)', [
+            page('class', 'Class', ['java', 'oop', 'class']),
+            page('object', 'Object', ['java', 'oop', 'object']),
+            page('encapsulation', 'Encapsulation', ['java', 'oop', 'encapsulation']),
+            page('abstraction', 'Abstraction', ['java', 'oop', 'abstraction']),
+            page('polymorphism', 'Polymorphism', ['java', 'oop', 'polymorphism']),
+            javaPages.find((item) => item.key === 'optional'),
+            javaPages.find((item) => item.key === 'records'),
+          ].filter(Boolean), ['java', 'oop']),
+          subtopic('exception-handling', 'Exception Handling', [], ['java', 'exceptions']),
+          subtopic('collections', 'Collections', [
+            javaPages.find((item) => item.key === 'streams'),
+          ].filter(Boolean), ['java', 'collections']),
+          subtopic('multithreading', 'Multithreading', [], ['java', 'concurrency', 'threads']),
+        ],
+        [],
+        ['java']
+      ),
+      topic('javascript', 'JavaScript', [], pagesFromCategory('javascript'), ['javascript', 'js']),
+    ],
+  },
+  {
+    key: 'payment-service-provider',
+    title: 'Payment Service Provider',
+    topics: [
+      topic('stripe', 'Stripe', [], [], ['stripe', 'payments', 'payment-service-provider']),
+      topic('billdesk', 'Billdesk', [], [], ['billdesk', 'payments', 'payment-service-provider']),
+      topic('razor', 'Razor', [], [], ['razor', 'payments', 'payment-service-provider']),
+      topic('boxpay', 'Boxpay', [], [], ['boxpay', 'payments', 'payment-service-provider']),
+    ],
+  },
+  {
+    key: 'platform',
+    title: 'Platform',
+    topics: [
+      legacyTopic('text', 'text', 'Text', ['text']),
+      legacyTopic('nodejs', 'nodejs', 'Node.js', ['nodejs', 'node']),
+      legacyTopic('json', 'json', 'JSON', ['json']),
+      legacyTopic('jwt', 'jwt', 'JWT', ['jwt', 'security']),
+      legacyTopic('git', 'git', 'Git', ['git', 'version-control']),
+      legacyTopic('email', 'email', 'Email', ['email', 'smtp', 'imap', 'pop3']),
+    ],
+  },
+];
+
+export function getDocumentationSection(sectionKey) {
+  return DOCUMENTATION_NAVIGATION.find((section) => section.key === sectionKey);
+}
+
+export function getDocumentationRoute(sectionKey, topicSlug, subtopicSlug, pageSlug) {
+  const section = getDocumentationSection(sectionKey);
+  const topic = section?.topics.find((item) => item.key === topicSlug);
+  if (!topic) return undefined;
+
+  if (!subtopicSlug) {
+    return { type: 'topic', sectionKey: section.key, topic };
+  }
+
+  const subtopic = topic.subtopics.find((item) => item.key === subtopicSlug);
+
+  if (!pageSlug) {
+    const directPage = topic.pages.find((item) => item.key === subtopicSlug);
+    if (directPage) return { type: 'page', sectionKey: section.key, topic, page: directPage };
+    if (subtopic) return { type: 'subtopic', sectionKey: section.key, topic, subtopic };
+    return undefined;
+  }
+
+  const pageItem = subtopic?.pages.find((item) => item.key === pageSlug);
+  if (!subtopic || !pageItem) return undefined;
+
+  return { type: 'page', sectionKey: section.key, topic, subtopic, page: pageItem };
+}
+
+export function getDocumentationSearchResults(query) {
+  const normalized = query.trim().toLowerCase();
+  if (!normalized) return [];
+
+  const results = [];
+
+  for (const section of DOCUMENTATION_NAVIGATION) {
+    for (const topicItem of section.topics) {
+      const topicMatches = `${topicItem.title} ${topicItem.key} ${topicItem.keywords.join(' ')}`
+        .toLowerCase()
+        .includes(normalized);
+
+      if (topicMatches) {
+        results.push({
+          type: 'topic',
+          sectionKey: section.key,
+          topic: topicItem,
+          path: `/content/${section.key}/${topicItem.key}`,
+        });
+      }
+
+      for (const subtopicItem of topicItem.subtopics) {
+        const subtopicMatches = `${subtopicItem.title} ${subtopicItem.key} ${subtopicItem.keywords.join(' ')}`
+          .toLowerCase()
+          .includes(normalized);
+
+        if (subtopicMatches) {
+          results.push({
+            type: 'subtopic',
+            sectionKey: section.key,
+            topic: topicItem,
+            subtopic: subtopicItem,
+            path: `/content/${section.key}/${topicItem.key}/${subtopicItem.key}`,
+          });
+        }
+
+        for (const pageItem of subtopicItem.pages) {
+          const pageMatches = `${pageItem.title} ${pageItem.key} ${(pageItem.keywords ?? []).join(' ')} ${pageItem.summary ?? ''}`
+            .toLowerCase()
+            .includes(normalized);
+
+          if (pageMatches) {
+            results.push({
+              type: 'page',
+              sectionKey: section.key,
+              topic: topicItem,
+              subtopic: subtopicItem,
+              page: pageItem,
+              path: `/content/${section.key}/${topicItem.key}/${subtopicItem.key}/${pageItem.key}`,
+            });
+          }
+        }
+      }
+
+      for (const pageItem of topicItem.pages) {
+        const pageMatches = `${pageItem.title} ${pageItem.key} ${(pageItem.keywords ?? []).join(' ')} ${pageItem.summary ?? ''}`
+          .toLowerCase()
+          .includes(normalized);
+
+        if (pageMatches) {
+          results.push({
+            type: 'page',
+            sectionKey: section.key,
+            topic: topicItem,
+            page: pageItem,
+            path: `/content/${section.key}/${topicItem.key}/${pageItem.key}`,
+          });
+        }
+      }
+    }
+  }
+
+  return results;
+}
diff --git a/src/layout/Sidebar.css b/src/layout/Sidebar.css
index 83baff2..bd937a2 100644
--- a/src/layout/Sidebar.css
+++ b/src/layout/Sidebar.css
@@ -174,3 +174,152 @@
     width: 100%;
   }
 }
+
+
+.sidebar__search-wrap {
+  position: relative;
+  margin-bottom: 0.5rem;
+}
+
+.sidebar__search-wrap .sidebar__search {
+  width: 100%;
+  box-sizing: border-box;
+  margin-bottom: 0;
+  padding-right: 3.2rem;
+}
+
+.sidebar__search-shortcut {
+  position: absolute;
+  right: 0.55rem;
+  top: 50%;
+  transform: translateY(-50%);
+  padding: 0.08rem 0.28rem;
+  border: 1px solid var(--color-border);
+  border-radius: 4px;
+  color: var(--color-muted);
+  font-size: 0.68rem;
+  line-height: 1.2;
+  background: var(--color-paper);
+}
+
+.sidebar__section {
+  margin-bottom: 0.25rem;
+}
+
+.sidebar__section-toggle {
+  display: flex;
+  align-items: center;
+  width: 100%;
+  padding: 0.15rem 0.4rem;
+  border: none;
+  background: transparent;
+  cursor: pointer;
+  text-align: left;
+}
+
+.sidebar__section-toggle .sidebar__section-label {
+  flex: 1;
+}
+
+.sidebar__tree-list {
+  list-style: none;
+  margin: 0.05rem 0 0.25rem;
+  padding: 0 0 0 0.65rem;
+}
+
+.sidebar__tree-list--root {
+  padding-left: 0.2rem;
+}
+
+.sidebar__tree-list--pages {
+  padding-left: 1rem;
+}
+
+.sidebar__tree-item {
+  margin: 0.05rem 0;
+}
+
+.sidebar__tree-header {
+  display: flex;
+  align-items: center;
+  gap: 0.45rem;
+  width: 100%;
+  padding: 0.32rem 0.4rem;
+  border: none;
+  border-radius: 6px;
+  background: transparent;
+  color: var(--color-muted);
+  cursor: pointer;
+  text-align: left;
+  font-size: 0.85rem;
+}
+
+.sidebar__tree-header:hover {
+  background: #e2e5ec;
+  color: var(--color-text);
+}
+
+.sidebar__tree-header--topic {
+  color: var(--color-text);
+}
+
+.sidebar__tree-header--active {
+  background: var(--color-accent-soft);
+  color: var(--color-accent);
+  font-weight: 600;
+}
+
+.sidebar__tree-header .sidebar__dot {
+  background: var(--color-accent);
+}
+
+.sidebar__tree-title {
+  flex: 1;
+}
+
+.sidebar__tree-header .sidebar__chevron {
+  margin-left: auto;
+}
+
+.sidebar__link--page {
+  margin-left: 0.15rem;
+}
+
+.sidebar__search-results {
+  list-style: none;
+  margin: 0;
+  padding: 0 0.1rem;
+}
+
+.sidebar__search-result {
+  display: flex;
+  flex-direction: column;
+  gap: 0.05rem;
+  padding: 0.35rem 0.5rem;
+  border-radius: 6px;
+  color: var(--color-muted);
+  text-decoration: none;
+  font-size: 0.82rem;
+}
+
+.sidebar__search-result:hover {
+  background: #e2e5ec;
+  color: var(--color-text);
+}
+
+.sidebar__search-result--active {
+  background: var(--color-accent-soft);
+  color: var(--color-accent);
+  font-weight: 600;
+}
+
+.sidebar__search-result-page {
+  white-space: pre;
+}
+
+.sidebar__empty {
+  padding: 0.35rem 0.5rem;
+  margin: 0;
+  color: var(--color-muted);
+  font-size: 0.82rem;
+}
diff --git a/src/layout/Sidebar.jsx b/src/layout/Sidebar.jsx
index 63ebeb3..ecb70ce 100644
--- a/src/layout/Sidebar.jsx
+++ b/src/layout/Sidebar.jsx
@@ -16,8 +16,12 @@
  */
 
 import { useEffect, useMemo, useState } from 'react';
-import { NavLink, useNavigate, useParams, useLocation } from 'react-router-dom';
+import { NavLink, useNavigate, useLocation } from 'react-router-dom';
 import { CATEGORIES } from '../data/topics/index.js';
+import {
+  DOCUMENTATION_NAVIGATION,
+  getDocumentationSearchResults,
+} from '../data/topics/navigation.js';
 import { getRecentTopics } from '../utils/recentTopics.js';
 import { paths } from '../routes/routes.config.js';
 import { useAuth } from '../context/AuthContext.jsx';
@@ -29,49 +33,156 @@ const PILLARS = [
   { key: 'store', label: 'Store' },
 ];
 
-/** Which pillar a given URL belongs to, so opening a direct link
- * (e.g. /build/tools) highlights the right tab automatically. */
 function pillarForPath(pathname) {
   if (pathname.startsWith('/build')) return 'build';
   if (pathname.startsWith('/store')) return 'store';
   return 'learn';
 }
 
+function hasChildren(item) {
+  return item.subtopics.length > 0 || item.pages.length > 0;
+}
+
 export default function Sidebar({ open }) {
   const navigate = useNavigate();
   const location = useLocation();
-  const { categoryKey: activeCategoryKey } = useParams();
   const { user, role } = useAuth();
   const canAuthorContent = role === 'admin' || role === 'editor';
 
   const [activePillar, setActivePillar] = useState(() => pillarForPath(location.pathname));
-  useEffect(() => setActivePillar(pillarForPath(location.pathname)), [location.pathname]);
-
   const [search, setSearch] = useState('');
   const [recent, setRecent] = useState([]);
+  const [expandedSections, setExpandedSections] = useState({});
+  const [expandedTopics, setExpandedTopics] = useState({});
+  const [expandedSubtopics, setExpandedSubtopics] = useState({});
 
-  useEffect(() => {
-    setRecent(getRecentTopics());
-  }, [activeCategoryKey]);
+  useEffect(() => setActivePillar(pillarForPath(location.pathname)), [location.pathname]);
+  useEffect(() => setRecent(getRecentTopics()), [location.pathname]);
 
   const trimmedSearch = search.trim().toLowerCase();
+  const searchResults = useMemo(() => getDocumentationSearchResults(search), [search]);
+
+  useEffect(() => {
+    if (!trimmedSearch) return;
+
+    const sections = {};
+    const topics = {};
+    const subtopics = {};
+
+    searchResults.forEach((result) => {
+      sections[result.sectionKey] = true;
+      topics[`${result.sectionKey}/${result.topic.key}`] = true;
+      if (result.subtopic) {
+        subtopics[`${result.sectionKey}/${result.topic.key}/${result.subtopic.key}`] = true;
+      }
+    });
+
+    setExpandedSections((prev) => ({ ...prev, ...sections }));
+    setExpandedTopics((prev) => ({ ...prev, ...topics }));
+    setExpandedSubtopics((prev) => ({ ...prev, ...subtopics }));
+  }, [trimmedSearch, searchResults]);
 
-  const expandedKeys = useMemo(() => {
-    if (trimmedSearch) {
-      return new Set(
-        CATEGORIES.filter((c) => c.topics.some((t) => t.title.toLowerCase().includes(trimmedSearch))).map((c) => c.key)
-      );
-    }
-    return new Set(activeCategoryKey ? [activeCategoryKey] : []);
-  }, [trimmedSearch, activeCategoryKey]);
-
-  const [manualOverrides, setManualOverrides] = useState({});
-  function isExpanded(categoryKey) {
-    if (categoryKey in manualOverrides) return manualOverrides[categoryKey];
-    return expandedKeys.has(categoryKey);
+  function toggle(setter, key, fallback = false) {
+    setter((prev) => ({ ...prev, [key]: !(prev[key] ?? fallback) }));
   }
-  function toggleGroup(categoryKey) {
-    setManualOverrides((prev) => ({ ...prev, [categoryKey]: !isExpanded(categoryKey) }));
+
+  function isSectionActive(section) {
+    return location.pathname.startsWith(`/content/${section.key}/`);
+  }
+
+  function isTopicActive(section, topic) {
+    const path = paths.documentationTopic(section.key, topic.key);
+    return location.pathname === path || location.pathname.startsWith(`${path}/`);
+  }
+
+  function isSubtopicActive(section, topic, subtopic) {
+    const path = paths.documentationSubtopic(section.key, topic.key, subtopic.key);
+    return location.pathname === path || location.pathname.startsWith(`${path}/`);
+  }
+
+  function renderPage(section, topic, page, subtopic = null) {
+    const path = subtopic
+      ? paths.documentationPage(section.key, topic.key, subtopic.key, page.key)
+      : `${paths.documentationTopic(section.key, topic.key)}/${page.key}`;
+
+    return (
+      <li key={page.key}>
+        <NavLink
+          to={path}
+          className={({ isActive }) => isActive
+            ? 'sidebar__link sidebar__link--active sidebar__link--page'
+            : 'sidebar__link sidebar__link--page'}
+        >
+          {page.title}
+        </NavLink>
+      </li>
+    );
+  }
+
+  function renderSubtopic(section, topic, subtopic) {
+    const key = `${section.key}/${topic.key}/${subtopic.key}`;
+    const active = isSubtopicActive(section, topic, subtopic);
+    const expanded = expandedSubtopics[key] ?? active;
+
+    return (
+      <li key={subtopic.key} className="sidebar__tree-item">
+        <button
+          type="button"
+          className={`sidebar__tree-header ${active ? 'sidebar__tree-header--active' : ''}`}
+          onClick={() => {
+            if (subtopic.pages.length === 0) {
+              navigate(paths.documentationSubtopic(section.key, topic.key, subtopic.key));
+              return;
+            }
+            toggle(setExpandedSubtopics, key, active);
+          }}
+          aria-expanded={subtopic.pages.length > 0 ? expanded : undefined}
+        >
+          <span className="sidebar__tree-title">{subtopic.title}</span>
+          <span className={`sidebar__chevron ${expanded ? 'sidebar__chevron--open' : ''}`}>›</span>
+        </button>
+        {expanded && subtopic.pages.length > 0 && (
+          <ul className="sidebar__tree-list sidebar__tree-list--pages">
+            {subtopic.pages.map((page) => renderPage(section, topic, page, subtopic))}
+          </ul>
+        )}
+      </li>
+    );
+  }
+
+  function renderTopic(section, topic) {
+    const key = `${section.key}/${topic.key}`;
+    const active = isTopicActive(section, topic);
+    const expanded = expandedTopics[key] ?? active;
+
+    return (
+      <li key={topic.key} className="sidebar__tree-item">
+        <button
+          type="button"
+          className={`sidebar__tree-header sidebar__tree-header--topic ${active ? 'sidebar__tree-header--active' : ''}`}
+          onClick={() => {
+            if (!hasChildren(topic)) {
+              navigate(paths.documentationTopic(section.key, topic.key));
+              return;
+            }
+            toggle(setExpandedTopics, key, active);
+          }}
+          aria-expanded={hasChildren(topic) ? expanded : undefined}
+        >
+          <span className="sidebar__dot" />
+          <span className="sidebar__tree-title">{topic.title}</span>
+          {hasChildren(topic) && (
+            <span className={`sidebar__chevron ${expanded ? 'sidebar__chevron--open' : ''}`}>›</span>
+          )}
+        </button>
+        {expanded && hasChildren(topic) && (
+          <ul className="sidebar__tree-list">
+            {topic.subtopics.map((subtopic) => renderSubtopic(section, topic, subtopic))}
+            {topic.pages.map((page) => renderPage(section, topic, page))}
+          </ul>
+        )}
+      </li>
+    );
   }
 
   if (!open) {
@@ -110,14 +221,17 @@ export default function Sidebar({ open }) {
 
       {activePillar === 'learn' && (
         <>
-          <input
-            type="search"
-            className="sidebar__search"
-            placeholder="Search topics…"
-            value={search}
-            onChange={(e) => setSearch(e.target.value)}
-            aria-label="Search topics"
-          />
+          <div className="sidebar__search-wrap">
+            <input
+              type="search"
+              className="sidebar__search"
+              placeholder="Search CodeTrove..."
+              value={search}
+              onChange={(event) => setSearch(event.target.value)}
+              aria-label="Search CodeTrove documentation"
+            />
+            <span className="sidebar__search-shortcut">⌘K</span>
+          </div>
 
           {canAuthorContent && (
             <button type="button" className="sidebar__new-btn" onClick={() => navigate(paths.createPage())}>
@@ -129,57 +243,74 @@ export default function Sidebar({ open }) {
             Practice
           </NavLink>
 
-          <p className="sidebar__section-label">Languages</p>
-
-          {CATEGORIES.map((category) => {
-            const matchingTopics = trimmedSearch
-              ? category.topics.filter((t) => t.title.toLowerCase().includes(trimmedSearch))
-              : category.topics;
-            if (trimmedSearch && matchingTopics.length === 0) return null;
-            const expanded = isExpanded(category.key);
-
-            return (
-              <div key={category.key} className="sidebar__group">
-                <button
-                  type="button"
-                  className="sidebar__group-header"
-                  onClick={() => toggleGroup(category.key)}
-                  aria-expanded={expanded}
-                >
-                  <span className="sidebar__dot" style={{ background: category.color }} />
-                  <span className="sidebar__group-title">{category.label}</span>
-                  <span className={`sidebar__chevron ${expanded ? 'sidebar__chevron--open' : ''}`}>›</span>
-                </button>
-                {expanded && (
+          {trimmedSearch ? (
+            <>
+              <p className="sidebar__section-label">Search results</p>
+              {searchResults.length === 0 ? (
+                <p className="sidebar__empty">No documentation matches "{search}".</p>
+              ) : (
+                <ul className="sidebar__search-results">
+                  {searchResults.map((result, index) => (
+                    <li key={`${result.type}-${result.path}-${index}`}>
+                      <NavLink
+                        to={result.path}
+                        className={({ isActive }) => isActive
+                          ? 'sidebar__search-result sidebar__search-result--active'
+                          : 'sidebar__search-result'}
+                      >
+                        <span>{result.topic.title}</span>
+                        {result.subtopic && <span>└── {result.subtopic.title}</span>}
+                        {result.page && (
+                          <span className="sidebar__search-result-page">
+                            {result.subtopic ? '     ├── ' : '└── '}{result.page.title}
+                          </span>
+                        )}
+                      </NavLink>
+                    </li>
+                  ))}
+                </ul>
+              )}
+            </>
+          ) : (
+            <>
+              {DOCUMENTATION_NAVIGATION.map((section) => {
+                const expanded = expandedSections[section.key] ?? isSectionActive(section);
+
+                return (
+                  <div key={section.key} className="sidebar__section">
+                    <button
+                      type="button"
+                      className="sidebar__section-toggle"
+                      onClick={() => toggle(setExpandedSections, section.key, isSectionActive(section))}
+                      aria-expanded={expanded}
+                    >
+                      <span className="sidebar__section-label">{section.title}</span>
+                      <span className={`sidebar__chevron ${expanded ? 'sidebar__chevron--open' : ''}`}>›</span>
+                    </button>
+
+                    {expanded && (
+                      <ul className="sidebar__tree-list sidebar__tree-list--root">
+                        {section.topics.map((topic) => renderTopic(section, topic))}
+                      </ul>
+                    )}
+                  </div>
+                );
+              })}
+
+              {recent.length > 0 && (
+                <>
+                  <p className="sidebar__section-label">Recent</p>
                   <ul className="sidebar__list">
-                    {matchingTopics.map((topic) => (
-                      <li key={topic.slug}>
-                        <NavLink
-                          to={paths.topic(category.key, topic.slug)}
-                          className={({ isActive }) => (isActive ? 'sidebar__link sidebar__link--active' : 'sidebar__link')}
-                        >
-                          {topic.title}
+                    {recent.map((item) => (
+                      <li key={`${item.categoryKey}-${item.slug}`}>
+                        <NavLink to={paths.topic(item.categoryKey, item.slug)} className="sidebar__link">
+                          {item.title}
                         </NavLink>
                       </li>
                     ))}
                   </ul>
-                )}
-              </div>
-            );
-          })}
-
-          {recent.length > 0 && !trimmedSearch && (
-            <>
-              <p className="sidebar__section-label">Recent</p>
-              <ul className="sidebar__list">
-                {recent.map((item) => (
-                  <li key={`${item.categoryKey}-${item.slug}`}>
-                    <NavLink to={paths.topic(item.categoryKey, item.slug)} className="sidebar__link">
-                      {item.title}
-                    </NavLink>
-                  </li>
-                ))}
-              </ul>
+                </>
+              )}
             </>
           )}
         </>
diff --git a/src/pages/content/TopicPage.jsx b/src/pages/content/TopicPage.jsx
index ff9b876..9d5bd83 100644
--- a/src/pages/content/TopicPage.jsx
+++ b/src/pages/content/TopicPage.jsx
@@ -12,6 +12,7 @@
 import { useEffect, useState } from 'react';
 import { useParams, Link } from 'react-router-dom';
 import { getTopic, getCategory } from '../../data/topics/index.js';
+import { getDocumentationRoute } from '../../data/topics/navigation.js';
 import { getTopicContent } from '../../data/topics/contentLoader.js';
 import { addRecentTopic } from '../../utils/recentTopics.js';
 import { paths } from '../../routes/routes.config.js';
@@ -20,48 +21,84 @@ import MarkdownContent from '../../components/MarkdownContent.jsx';
 import './ContentPages.css';
 
 export default function TopicPage() {
-  const { categoryKey, topicSlug } = useParams();
+  const { categoryKey, topicSlug, sectionKey, subtopicSlug, pageSlug } = useParams();
   const { user } = useAuth();
   const [content, setContent] = useState('');
-  const topic = getTopic(categoryKey, topicSlug);
-  const category = getCategory(categoryKey);
+
+  const nestedRoute = sectionKey
+    ? getDocumentationRoute(sectionKey, topicSlug, subtopicSlug, pageSlug)
+    : undefined;
+  const legacyTopic = !nestedRoute && !sectionKey ? getTopic(categoryKey, topicSlug) : undefined;
+  const legacyCategory = legacyTopic ? getCategory(categoryKey) : undefined;
 
   useEffect(() => {
-    if (topic) {
-      addRecentTopic({ categoryKey, slug: topicSlug, title: topic.title });
-      // Load markdown content
-      const md = getTopicContent(categoryKey, topicSlug);
-      setContent(md);
+    if (legacyTopic) {
+      addRecentTopic({ categoryKey, slug: topicSlug, title: legacyTopic.title });
+      setContent(getTopicContent(categoryKey, topicSlug));
+      return;
+    }
+
+    const page = nestedRoute?.page;
+    const subtopic = nestedRoute?.subtopic;
+    const topic = nestedRoute?.topic;
+
+    if (page?.contentKey) {
+      const [contentCategory, contentSlug] = page.contentKey.split('/');
+      setContent(getTopicContent(contentCategory, contentSlug));
+    } else if (page?.summary) {
+      setContent(`## ${page.title}\n\n${page.summary}`);
+    } else if (subtopic) {
+      setContent(`## ${subtopic.title}\n\nThis documentation section is defined in the navigation metadata.`);
+    } else if (topic) {
+      setContent(`## ${topic.title}\n\nThis documentation topic is defined in the navigation metadata.`);
+    } else {
+      setContent('');
     }
-  }, [categoryKey, topicSlug, topic]);
+  }, [categoryKey, topicSlug, legacyTopic, nestedRoute]);
 
-  if (!topic) {
+  if (!legacyTopic && !nestedRoute) {
     return (
       <div className="content-page">
         <h1>Topic not found</h1>
         <p>
-          Couldn't find "{topicSlug}" under "{categoryKey}".{' '}
-          <Link to={paths.category(categoryKey)}>Back to category</Link>
+          Couldn't find "{topicSlug}" in the documentation hierarchy.{' '}
+          <Link to={paths.home()}>Back to dashboard</Link>
         </p>
       </div>
     );
   }
 
-  const isLocked = topic.restricted && !user;
+  const page = nestedRoute?.page;
+  const subtopic = nestedRoute?.subtopic;
+  const documentationTopic = nestedRoute?.topic;
+  const title = page?.title || subtopic?.title || documentationTopic?.title || legacyTopic.title;
+  const tags = page?.keywords || documentationTopic?.keywords || legacyTopic.tags || [];
+  const isLocked = legacyTopic?.restricted && !user;
 
   return (
     <article className="content-page">
       <p className="content-page__breadcrumb">
-        <Link to={paths.category(categoryKey)}>{categoryKey}</Link>
+        {nestedRoute ? (
+          <>
+            <Link to={paths.documentationTopic(nestedRoute.sectionKey, documentationTopic.key)}>
+              {documentationTopic.title}
+            </Link>
+            {subtopic && <> / {subtopic.title}</>}
+          </>
+        ) : (
+          <Link to={paths.category(categoryKey)}>{legacyCategory?.label || categoryKey}</Link>
+        )}
       </p>
 
-      <h1>{topic.title}</h1>
+      <h1>{title}</h1>
 
-      <div className="content-page__tags">
-        {topic.tags.map((tag) => (
-          <span key={tag} className="content-page__tag">{tag}</span>
-        ))}
-      </div>
+      {tags.length > 0 && (
+        <div className="content-page__tags">
+          {tags.map((tag) => (
+            <span key={tag} className="content-page__tag">{tag}</span>
+          ))}
+        </div>
+      )}
 
       {isLocked ? (
         <div className="content-page__locked">
@@ -75,13 +112,13 @@ export default function TopicPage() {
         <MarkdownContent>{content}</MarkdownContent>
       )}
 
-      {topic.gifUrl && !isLocked && (
-        <img src={topic.gifUrl} alt={`${topic.title} demo`} className="content-page__gif" />
+      {legacyTopic?.gifUrl && !isLocked && (
+        <img src={legacyTopic.gifUrl} alt={`${legacyTopic.title} demo`} className="content-page__gif" />
       )}
 
-      {topic.relatedTool && !isLocked && (
+      {legacyTopic?.relatedTool && !isLocked && (
         <p className="content-page__tool-link">
-          Try it: <code>{topic.relatedTool}</code> tool (coming soon)
+          Try it: <code>{legacyTopic.relatedTool}</code> tool (coming soon)
         </p>
       )}
     </article>
diff --git a/src/routes/routes.config.js b/src/routes/routes.config.js
index 7abaf0c..8e975df 100644
--- a/src/routes/routes.config.js
+++ b/src/routes/routes.config.js
@@ -12,6 +12,9 @@ export const paths = {
   // LEARN
   category: (categoryKey) => `/content/${categoryKey}`,
   topic: (categoryKey, slug) => `/content/${categoryKey}/${slug}`,
+  documentationTopic: (sectionKey, topicKey) => `/content/${sectionKey}/${topicKey}`,
+  documentationSubtopic: (sectionKey, topicKey, subtopicKey) => `/content/${sectionKey}/${topicKey}/${subtopicKey}`,
+  documentationPage: (sectionKey, topicKey, subtopicKey, pageKey) => `/content/${sectionKey}/${topicKey}/${subtopicKey}/${pageKey}`,
   practice: () => '/learn/practice',
   createPage: () => '/create-page',
   drafts: () => '/drafts',

```