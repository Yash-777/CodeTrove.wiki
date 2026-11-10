
Gif Images: https://chatgpt.com/c/6aed9a41-b8b0-83ee-bffc-471551495322


```
Remove:
http://localhost:5173/#/content/tree/api-integration/rest/http-methods
http://localhost:5173/#/content/tree/api-integration/rest/status-codes

redirect to 
http://localhost:5173/#/content/tree/networking/protocols/http-https

HTTP/HTTPS & Redirects -> change to -> HTTP/HTTPS - Status-codes

https://scastie.scala-lang.org/api/progress-sse/m13DCH7sTIONTs3uA77aTg
502 Bad Gateway: cloudflare
```

```
  function isNavigationPartition(node) { // CodeTrove\src\layout\Sidebar.jsx
    //return node.key === 'core' || node.key === 'advanced';
    return node.path === 'languages/java/core' || node.path === 'languages/java/advanced';
  }
```

CodeTrove\src\components\MermaidDiagram.jsx
```jsx
import { useEffect, useId, useState } from 'react';
import './MermaidDiagram.css';

let mermaidInitialized = false;

export default function MermaidDiagram({ chart, title = 'Mermaid diagram' }) {
  const reactId = useId();
  const diagramId = `codetrove-mermaid-${reactId.replace(/[^a-zA-Z0-9_-]/g, '')}`;
  const [rendered, setRendered] = useState({ svg: '', error: '' });

  useEffect(() => {
    let cancelled = false;
    setRendered({ svg: '', error: '' });

    async function renderDiagram() {
      try {
        const mermaidModule = await import('mermaid');
        const mermaid = mermaidModule.default;
        if (!mermaidInitialized) {
          mermaid.initialize({
            startOnLoad: false,
            securityLevel: 'strict',
            //theme: 'default', look: 'classic',
            theme: 'redux-color', look: 'neo',
            htmlLabels: false,
            flowchart: {
              theme: 'default', look: 'classic', layout: 'dagre', curve: 'linear',
              wrappingWidth: 400, // keeps labels like "Application configuration" on one line
            },
          });
          mermaidInitialized = true;
        }

        const result = await mermaid.render(diagramId, chart.trim());
        if (!cancelled) setRendered({ svg: result.svg, error: '' });
      } catch (error) {
        if (!cancelled) {
          setRendered({
            svg: '',
            error: error instanceof Error ? error.message : 'This Mermaid diagram could not be rendered.',
          });
        }
      }
    }

    renderDiagram();
    return () => { cancelled = true; };
  }, [chart, diagramId]);

  return (
    <figure className="markdown-mermaid" aria-label={title}>
      {rendered.svg ? (
        <div className="markdown-mermaid__canvas" role="img" aria-label={title} dangerouslySetInnerHTML={{ __html: rendered.svg }} />
      ) : rendered.error ? (
        <div className="markdown-mermaid__fallback" role="status">
          <p>Diagram unavailable; showing its source instead.</p>
          <pre><code>{chart.trim()}</code></pre>
        </div>
      ) : (
        <div className="markdown-mermaid__loading" role="status">Rendering diagram…</div>
      )}
    </figure>
  );
}
```

http://localhost:5173/#/content/tree/web-languages/markdown  move diagrams as subsectio of markdown.

```
https://www.mermaid.tools/flowchart/
https://mermaid.ai/open-source/syntax/flowchart.html
```
<table>
  <tr>
    <th>Write Markdown</th>
    <th>Render preview</th>
  </tr>
<tr> <td>

````md
```mermaid
---
config:
  theme: default
  look: classic
  layout: dagre
---
flowchart LR
  A[Write] --> B[Preview] --> C[Export]
```
````

</td><td>

```mermaid
---
config:
  theme: default
---
flowchart LR
  A[Write] --> B[Preview] --> C[Export]
```

</td> </tr>
<tr> <td>

````md
```mermaid
flowchart LR
  A[Write] --> B[Preview] --> C[Export]
```
````

</td><td>

```mermaid
flowchart LR
  A[Write] --> B[Preview] --> C[Export]
```

</td> </tr>
  <tr> <td>
  
````md
```mermaid
---
config:
  theme: default
  look: classic
---
sequenceDiagram
    participant A as Author
    participant E as Editor
    participant P as Markdown processor
    participant O as HTML/PDF/site
    A->>E: Write .md or .markdown text
    E->>P: Preview or build
    P->>O: Convert Markdown to output
    O-->>A: Read, publish, print, or share
```
````

</td><td>

```mermaid
---
config:
  theme: default
  look: classic
---
sequenceDiagram
    participant A as Author
    participant E as Editor
    participant P as Markdown processor
    participant O as HTML/PDF/site
    A->>E: Write .md or .markdown text
    E->>P: Preview or build
    P->>O: Convert Markdown to output
    O-->>A: Read, publish, print, or share
```

</td> </tr>
  <tr> <td>
  
````md
```mermaid
---
config:
  theme: redux-color
  look: neo
---
sequenceDiagram
    participant A as Author
    participant E as Editor
    participant P as Markdown processor
    participant O as HTML/PDF/site
    A->>E: Write .md or .markdown text
    E->>P: Preview or build
    P->>O: Convert Markdown to output
    O-->>A: Read, publish, print, or share
```
````

</td><td>

```mermaid
---
config:
  theme: redux-color
  look: neo
---
sequenceDiagram
  autonumber
  actor Customer
  participant Web as Web app
  participant API as API gateway
  participant Bank
  Customer->>Web: Place order
  Web->>API: POST /orders
  activate API
  API->>Bank: Authorise payment
  Bank-->>API: Approved
  API-->>Web: 201 Created
  deactivate API
  Web-->>Customer: Order confirmed
  Note over Customer,Bank: One order, one transaction
```

</td> </tr>

</table>

---



```
http://localhost:5173/#/build/tools/cryptography
Keccak-384 Hash Generator Online: https://www.javainuse.com/keccak-384

https://www.javainuse.com/json2graphql
```