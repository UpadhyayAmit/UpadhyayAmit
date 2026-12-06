<div align="center">

## Hi, I'm Amit 👋

### 🧠 AI Systems Architect · ☁️ Azure OpenAI & .NET · 🚀 Builder of live products

I design and ship production AI and distributed systems on **Azure OpenAI and .NET**,<br/>
and I build my own products end to end on **Next.js, TypeScript and Vercel**.

[![Website](https://img.shields.io/badge/amitupadhyay.com-000?style=for-the-badge&logo=astro&logoColor=white)](https://www.amitupadhyay.com)
[![AI Wisdom](https://img.shields.io/badge/aiwisdom.dev-7c3aed?style=for-the-badge&logo=openai&logoColor=white)](https://www.aiwisdom.dev)
[![X](https://img.shields.io/badge/@amitupadhyay__ai-000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/amitupadhyay_ai)

</div>

---

## 🏛️ Flagship: AI Wisdom · [aiwisdom.dev](https://www.aiwisdom.dev)

An AI engineering knowledge platform, certification engine and agent-readable API, built and run solo.

| 📚 Articles | 🗂️ Domains | 📝 Mock exams | ❓ Practice questions | 🏅 Cert vendors |
|:---:|:---:|:---:|:---:|:---:|
| **175+** | **18** | **45+** | **2,600+** | **10+** |

```mermaid
flowchart LR
    H["👩‍💻 Engineers"] --> W
    A["🤖 AI agents"] --> M

    subgraph V["▲ Vercel"]
        W["Next.js site<br/>articles · roadmap"]
        E["Mock-exam engine<br/>scores · badges"]
        T["Interactive tools<br/>RAG visualiser · Prompt Lab"]
        M["Machine interface<br/>MCP server · OpenAPI · llms.txt · Markdown"]
    end

    W --> E
    W --> T
    E --> DB[("PostgreSQL")]
    W --> C[("Upstash Redis<br/>cache")]
    M --> W

    classDef user fill:#2563eb,stroke:#1e3a8a,color:#fff,stroke-width:2px
    classDef ai fill:#9333ea,stroke:#581c87,color:#fff,stroke-width:2px
    classDef app fill:#0d9488,stroke:#134e4a,color:#fff,stroke-width:2px
    classDef api fill:#ea580c,stroke:#7c2d12,color:#fff,stroke-width:2px
    classDef data fill:#dc2626,stroke:#7f1d1d,color:#fff,stroke-width:2px
    classDef store fill:#16a34a,stroke:#14532d,color:#fff,stroke-width:2px
    classDef tool fill:#ca8a04,stroke:#713f12,color:#fff,stroke-width:2px
    class H user
    class A ai
    class W app
    class E,T tool
    class M api
    class DB store
    class C data
    style V fill:#0f172a,stroke:#38bdf8,stroke-width:2px,color:#38bdf8
    linkStyle default stroke:#38bdf8,stroke-width:2px
```

> 💡 **Design bet:** content is an API first, and the website is one client of it. Being the source an agent cites is worth more than the pageview.

---

## 🚀 Things I've shipped

| | Project (live) | What it is | Key engineering decision |
|:---:|---|---|---|
| 🌳 | **Git Worktree Studio** · [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=AmitUpadhyay.git-worktree-studio) | VS Code extension for parallel multi-branch work with git worktrees, plus a 27-tool MCP server for AI agents | Each branch gets its own folder so agents and humans work side by side without stashing |
| 📈 | **BazaarPulse** · [bazaarpulse.app](https://www.bazaarpulse.app) | Indian market intelligence with live NSE data | Unreliable upstream isolated behind one client, with a Redis read-through cache tuned to market hours |
| 🐍 | **PyAnimate** · [pyanimate.com](https://www.pyanimate.com) | Learn algorithms by watching Python execute line by line | Python runs in the browser via Pyodide (WASM): no backend, and the sandbox comes free |
| ⚙️ | **How Things Work** · [howthingswork.live](https://www.howthingswork.live) | Interactive internals of React Fiber, .NET GC, JIT, Azure Functions | React Flow and MDX keep the per-topic authoring cost low |
| 🧮 | **SutraFlow** · [sutraflow.app](https://www.sutraflow.app) | Interactive Vedic Mathematics learning | Generated problems are validated so every exercise is mathematically correct |
| 🧰 | **File Suite** · [filesuite.dev](https://www.filesuite.dev) | Private, browser-only developer tools (JSON, JWT, regex, diff) | Also packaged as a Claude Code plugin so the same tools run inside coding agents |

> 🔒 Source code for these products is private. Every project above is live, so you can try it directly.

<details>
<summary><b>📈 BazaarPulse: how live market data stays fast and reliable</b></summary>

```mermaid
%%{init: {'theme':'base','themeVariables':{'actorBkg':'#2563eb','actorTextColor':'#ffffff','actorBorder':'#1e3a8a','actorLineColor':'#38bdf8','signalColor':'#38bdf8','signalTextColor':'#38bdf8','sequenceNumberColor':'#ffffff','labelBoxBkgColor':'#ea580c','labelTextColor':'#ffffff','labelBoxBorderColor':'#7c2d12','loopTextColor':'#38bdf8'}}}%%
sequenceDiagram
    autonumber
    participant U as 👤 User
    participant N as Next.js API
    participant R as Upstash Redis
    participant C as NSE client
    participant X as NSE
    U->>N: Request quote / screener
    N->>R: Read cache
    alt ✅ Cache hit
        rect rgba(22,163,74,0.25)
        R-->>N: Cached data
        end
    else ⚠️ Cache miss
        rect rgba(234,88,12,0.25)
        N->>C: Fetch
        C->>X: Browser-like request (auto cookie refresh)
        X-->>C: Market data
        C-->>N: Normalised data
        N->>R: Write with market-hours TTL
        end
    end
    N-->>U: Response
```

</details>

<details>
<summary><b>🌳 Git Worktree Studio: humans and AI agents on parallel branches</b></summary>

```mermaid
flowchart LR
    Dev["👨‍💻 Developer<br/>VS Code UI"] --> Ext["Git Worktree Studio"]
    AI["🤖 Claude · Copilot · GPT"] -- "MCP (27 tools)" --> Ext
    Ext --> R[("Git repo")]
    R --> W1["📁 main"]
    R --> W2["📁 feat-auth"]
    R --> W3["📁 fix-bug"]

    classDef user fill:#2563eb,stroke:#1e3a8a,color:#fff,stroke-width:2px
    classDef ai fill:#9333ea,stroke:#581c87,color:#fff,stroke-width:2px
    classDef app fill:#0d9488,stroke:#134e4a,color:#fff,stroke-width:2px
    classDef api fill:#ea580c,stroke:#7c2d12,color:#fff,stroke-width:2px
    classDef data fill:#dc2626,stroke:#7f1d1d,color:#fff,stroke-width:2px
    classDef store fill:#16a34a,stroke:#14532d,color:#fff,stroke-width:2px
    classDef tool fill:#ca8a04,stroke:#713f12,color:#fff,stroke-width:2px
    class Dev user
    class AI ai
    class Ext api
    class R store
    class W1 app
    class W2 tool
    class W3 data
    linkStyle default stroke:#38bdf8,stroke-width:2px
```

</details>

<details>
<summary><b>🐍 PyAnimate: zero-backend Python execution</b></summary>

```mermaid
flowchart LR
    E["Monaco editor"] --> P["Pyodide<br/>CPython in WebAssembly"]
    P --> T["Execution trace"]
    T --> A["Step-by-step animation"]
    T --> B["Big O charts"]

    classDef user fill:#2563eb,stroke:#1e3a8a,color:#fff,stroke-width:2px
    classDef ai fill:#9333ea,stroke:#581c87,color:#fff,stroke-width:2px
    classDef app fill:#0d9488,stroke:#134e4a,color:#fff,stroke-width:2px
    classDef api fill:#ea580c,stroke:#7c2d12,color:#fff,stroke-width:2px
    classDef data fill:#dc2626,stroke:#7f1d1d,color:#fff,stroke-width:2px
    classDef store fill:#16a34a,stroke:#14532d,color:#fff,stroke-width:2px
    classDef tool fill:#ca8a04,stroke:#713f12,color:#fff,stroke-width:2px
    class E user
    class P ai
    class T api
    class A app
    class B tool
    linkStyle default stroke:#38bdf8,stroke-width:2px
```

</details>

---

## 🛠️ What I work with

<p align="center">
  <img src="https://skillicons.dev/icons?i=azure,dotnet,cs,kafka,docker,kubernetes&theme=dark" alt=".NET and Azure stack" /><br/>
  <img src="https://skillicons.dev/icons?i=nextjs,react,ts,astro,tailwind,vercel&theme=dark" alt="Web stack" /><br/>
  <img src="https://skillicons.dev/icons?i=postgres,redis,supabase,py,vscode,githubactions&theme=dark" alt="Data and tooling" />
</p>

| 🤖 AI | ⚙️ Backend | 🎨 Frontend | ☁️ Cloud and data |
|---|---|---|---|
| Azure OpenAI, RAG, agents, MCP, prompt evaluation | .NET / C#, ASP.NET Core, microservices, Kafka, .NET Aspire | Next.js, React, TypeScript, Astro, Tailwind CSS | Azure, Vercel, PostgreSQL, Redis (Upstash), Supabase |

---

## 🧭 How I build

```mermaid
flowchart LR
    P["🎯 Problem"] --> C["📏 Constraints"] --> D["🏗️ Design"] --> S["🚢 Ship small"] --> M["📊 Measure in prod"] --> L["📝 Write down the trade-off"]
    L -. next iteration .-> P

    classDef user fill:#2563eb,stroke:#1e3a8a,color:#fff,stroke-width:2px
    classDef ai fill:#9333ea,stroke:#581c87,color:#fff,stroke-width:2px
    classDef app fill:#0d9488,stroke:#134e4a,color:#fff,stroke-width:2px
    classDef api fill:#ea580c,stroke:#7c2d12,color:#fff,stroke-width:2px
    classDef data fill:#dc2626,stroke:#7f1d1d,color:#fff,stroke-width:2px
    classDef store fill:#16a34a,stroke:#14532d,color:#fff,stroke-width:2px
    classDef tool fill:#ca8a04,stroke:#713f12,color:#fff,stroke-width:2px
    class P user
    class C ai
    class D api
    class S app
    class M tool
    class L store
    linkStyle default stroke:#38bdf8,stroke-width:2px
```

- 🛡️ Treat every third-party dependency as unreliable: isolate it, cache it, degrade gracefully.
- 💻 Move compute to the client when it deletes a whole class of infrastructure.
- 🔌 Design content and features as APIs first, so people and agents can both use them.

---

## ✍️ Latest writing

<!-- BLOG-POST-LIST:START -->
<!-- BLOG-POST-LIST:END -->

➡️ More at [aiwisdom.dev](https://www.aiwisdom.dev)
