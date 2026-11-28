---
name: obsidian-note-writer
description: >
  Generate technical, architecture, and study notes formatted strictly for the user's
  Obsidian vault. Enforces exact heading hierarchy (# -> #### -> #####), zero bold/italics/quotes/HRs,
  ultra-compact line spacing, unpadded pipe tables, explicit code fences (including css for colorful
  highlighting), interview Q&A blocks, and integrated transparent dark-mode Mermaid diagrams.
version: 1.0.0
---

# Obsidian Note Writer Skill

Use this skill whenever the user asks to create, convert, rewrite, or format a technical note, study guide, architecture reference, troubleshooting runbook, or interview prep document for Obsidian.

Every formatting rule below is mandatory. Do not revert to generic Markdown styling.

---

## 1. Heading Hierarchy Rules

Follow this exact three-tier heading structure. **Never use `##` (H2), `###` (H3), or `######` (H6).**

| Level | Syntax | Usage | Rules |
| :--- | :--- | :--- | :--- |
| H1 | `# <Title>` | Single top-level document title | Exactly once at line 1. Use an em-dash (`—`) if adding a subtitle (e.g., `# Amazon EKS Networking — Enterprise Production Architect Guide`). |
| H4 | `#### <N>. <Heading>` | Major numbered sections | Use sentence case (capitalize only the first word, proper nouns, and acronyms). Final closing summary may be unnumbered (e.g., `#### Final architectural recommendation`). |
| H5 | `##### <Sub-heading>` | All sub-sections and Q&A questions | Used for every child grouping under an `####` section. |

### Mandatory Sub-Heading Rule (`##### `)

Whenever an `#### <N>. <Section>` contains sub-sections, classify **all** of the following as `##### ` (with a single space after `#####`):

- Decimal sub-sections: `##### 19.1 <Sub-heading>`, `##### 19.2 <Sub-heading>`
- Lettered sub-sections: `##### A. <Sub-heading>`, `##### B. <Sub-heading>`
- Named options / patterns / levels / scenarios:
  - `##### Option A — <Title>`
  - `##### Scenario A — <Title>`
  - `##### Level 1 — <Title>`
- Conceptual sub-headers inside a section:
  - `##### Architect's decision at a glance`
  - `##### Architect readiness checklist`
- Interview or FAQ question headings:
  - `##### Q1. <Question text?>`
  - `##### Q2. <Question text?>`

---

## 2. Zero Text Decoration Rule (No Bold, Italics, Blockquotes, or Horizontal Rules)

The note body must remain visually clean and scannable in Obsidian without typographic clutter.

- **NO bold:** Never use `**text**` or `__text__` anywhere in the note—not in headings, not in list lead-ins, not in table headers, not in callouts, not in Q&A prefixes.
- **NO italics:** Never use `*text*` or `_text_` anywhere in the note.
- **NO blockquotes:** Never use `>` callouts or Obsidian `> [!note]` blocks.
- **NO horizontal rules:** Never use `---`, `***`, or `___` between sections.
- **Inline code (single backticks):** Use `` `...` `` **only** for literal technical tokens, CIDRs, fields, flags, statuses, filenames, or CLI values (e.g., `` `/28` ``, `` `namespaceSelector` ``, `` `maxPods` ``, `` `ContainerCreating` ``).

### Plain-Text Equivalents for Emphasis

Instead of bold or blockquotes, use clean plain-text lead-ins followed by a colon (`:`):

- Bullet lists:
  `- AWS VPC CNI: Connects Kubernetes Pods to the AWS VPC network.`
- Numbered lists:
  `1. External entry: Route 53, CloudFront, AWS WAF, ALB/NLB.`
- Callouts and advisory notes:
  `Enterprise recommendation: Start with VPC CNI and introduce Cilium only when documented requirements justify it.`
  `Architect response: Check Pod events first, then inspect CNI logs and subnet capacity.`
  `Common causes: CNI errors, subnet IP exhaustion, or failed ENI attachment.`
  `Version note: Verify add-on and cluster versions before production rollout.`
- Readiness checklists / term-definition blocks:
  Place the plain-text topic on one line and its details on the next line prefixed by a single tab (`\t`):
  ```
  VPC CNI and IPAM
  	ENIs, secondary IPs, prefix delegation, custom networking, IPv4/IPv6, subnet capacity.
  ```

---

## 3. Ultra-Compact Whitespace & Spacing Rules

Maintain strict line-spacing consistency across the entire note:

| Element Boundary | Required Blank Lines |
| :--- | :--- |
| After `#`, `####`, or `#####` headings | **0 blank lines** |
| Between consecutive paragraphs | **0 blank lines** |
| Before and after bullet (`-`) or numbered (`1.`) lists | **0 blank lines** |
| Before and after standard code blocks (`bash`, `yaml`, `css`, etc.) | **0 blank lines** |
| Before a new `####` or `#####` heading (normal flow) | **0 blank lines** |
| **Before** a Markdown table | **Exactly 1 blank line** |
| **After** a Markdown table | **0 blank lines** |
| **Before** a `mermaid` code block | **Exactly 1 blank line** |
| **After** a `mermaid` code block | **Exactly 1 blank line** |

---

## 4. Table Format Rules

All tables must use compact, unpadded pipe syntax:

1. Leave **1 blank line before** the table and **0 blank lines after** the table.
2. Put **no padding spaces** around pipe characters (`|`).
3. Use minimal three-hyphen separators (`|---|---|---|`) with **no alignment colons** (`:---`).
4. Never put bold (`**`) in header cells or first-column labels.
5. Keep each cell concise on a single line (do not use `<br>` inside table cells).

Example:

|Control|Best use|Example|
|---|---|---|
|NetworkPolicy|East-west Pod traffic|Only frontend Pods may call backend Pods|
|Security groups for Pods|AWS network access boundary|Permit a workload to reach RDS on TCP/5432|
|IAM / EKS Pod Identity|AWS API authorization|Permit an application to read a specific S3 bucket|

---

## 5. Code Snippets & Colorful `css` Highlighting Rule

Every fenced code block **must** specify a language identifier immediately after the opening triple backticks. Never emit bare ```` ``` ```` fences.

### Language Selection Matrix

- Use exact technical languages for runnable commands, manifests, queries, and real source code:
  - ```` ```bash ```` for shell/CLI commands (`kubectl`, `aws`, `helm`, `cilium`, Linux diagnostics)
  - ```` ```yaml ```` for Kubernetes manifests, Helm values, GitHub Actions, Docker Compose
  - ```` ```json ```` for IAM policies, API payloads, JSON configs
  - ```` ```hcl ```` for Terraform configurations
  - ```` ```sql ````, ```` ```python ````, ```` ```go ````, etc. for corresponding code
- **Use ```` ```css ```` for colorful highlighting regardless of context:**
  Whenever a snippet contains pseudo-code, packet-flow breakdowns, architecture mappings, decision trees, key-value summaries, log excerpts, route tables, or any non-runnable technical block where richer syntax coloring improves readability in Obsidian, tag the fence as ```` ```css ```` so Obsidian applies vibrant multi-color syntax highlighting.

### Code Block Spacing

Keep **0 blank lines** before and after standard code blocks:

```bash
kubectl -n kube-system get ds aws-node
kubectl get networkpolicy -A
```

---

## 6. Question & Answer / Interview Section Format

When including an interview, FAQ, or review questions section:

1. Open the section with a numbered H4 heading:
   `#### 15. <Topic> architect interview questions and answers`
2. Format every question as an H5 heading with `Q<N>. ` prefix (plain text, no bold):
   `##### Q1. Would you use VPC CNI or Cilium for a large enterprise EKS platform?`
3. Start the answer on the very next line (0 blank lines) in direct, authoritative, first-person architect prose. Multi-step answers may use compact numbered or bulleted lists with 0 blank lines around them.

Example:
##### Q1. How do you troubleshoot intermittent Pod connectivity?
I would isolate the failure by layer:
1. DNS resolution and Service discovery.
2. Pod readiness, endpoints, and source/destination addresses.
3. NetworkPolicy and security-group decisions.
4. VPC routes, NACLs, and return paths.
I would correlate timestamps across Kubernetes events, CNI logs, VPC Flow Logs, and application telemetry to separate network drops from application timeouts.

---

## 7. Integrated Technical Diagrams (`mermaid-diagram` v1.2.0 Spec)

All technical diagrams inside the note must be written as inline `mermaid` blocks (with **1 blank line before and 1 blank line after** the fence) following the dark-mode transparent architecture specification below.

### Core Visual Principles

1. **Strict Transparent Surfaces (`fill:none` / `transparent`):** Never assign solid dark or bright background fills to nodes or subgraphs. Diagrams must blend seamlessly onto any dark Obsidian theme canvas.
2. **Rule A — 20%-Lightened Node Text Matched to Stroke Hue:** Every node class pairs a vibrant semantic border (`stroke`) with an ultra-light, hue-matched text color (`color`) so text remains crisp and harmonious on dark backgrounds.
3. **Rule B — Milky-White Edge Labels & Subgraph Titles:** Always include the `%%{init: ...}%%` directive so edge labels, text, and subgraph titles render in legible milky-white (`#f8fafc`) over a dark edge-label mask (`#0f172a`), with `htmlLabels: false` and `useMaxWidth: false` to prevent text clipping in Obsidian.
4. **Monospace Typography:** Use `ui-monospace,SFMono-Regular,Menlo,Consolas,monospace`, `15px` for standard nodes (`stroke-width:1.5px`), and `16px` bold for hero entry nodes and primary subgraph headers.
5. **Deterministic 0-Indexed Edge Coloring:** Declare all links sequentially in Section 2 and color every edge with `linkStyle` matching its **source node's stroke color** (`stroke-width:2px`). Remember that invisible layout links (`~~~`) also consume index numbers.

### Flowchart Architecture Template (6 Mandatory Sections)

Always organize `flowchart` diagrams into these exact 6 numbered comment blocks:

1. `%% 1. Subgraph Hierarchies & Node Declarations`
2. `%% 2. Link Declarations (sequence order strictly indexes linkStyle)`
3. `%% 3. Base & Class Definitions`
4. `%% 4. Assign Classes to Nodes`
5. `%% 5. Subgraph Boundary Styles`
6. `%% 6. Edge Styling (colored by source node)`

#### Required `%%{init}%%` Directive for Flowcharts

```mermaid
%%{init: {
  'theme': 'base',
  'flowchart': {
    'curve': 'basis',
    'nodeSpacing': 25,
    'rankSpacing': 35,
    'padding': 12,
    'htmlLabels': false,
    'useMaxWidth': false
  },
  'themeVariables': {
    'fontFamily': 'ui-monospace,SFMono-Regular,Menlo,Consolas,monospace',
    'primaryTextColor': '#f8fafc',
    'textColor': '#f8fafc',
    'titleColor': '#f8fafc',
    'lineColor': '#38bdf8',
    'edgeLabelBackground': '#0f172a'
  }
}}%%
```

### Semantic Node Color Palette (18 Roles — Rule A Compliant)

Include `classDef default` plus only the semantic classes used in the diagram:

| Class Name | Semantic Role | Stroke Hex | Text Hex | Style Definition |
| :--- | :--- | :--- | :--- | :--- |
| `default` | Base node fallback | — | — | `classDef default fill:none,stroke-width:1.5px,font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace,font-size:15px;` |
| `userNode` | External user, client, Internet | `#60a5fa` | `#eff6ff` | `classDef userNode fill:none,stroke:#60a5fa,stroke-width:1.5px,color:#eff6ff,font-size:16px,font-weight:bold;` |
| `apiNode` | API Gateway, ALB/NLB, Ingress | `#c084fc` | `#faf5ff` | `classDef apiNode fill:none,stroke:#c084fc,stroke-width:1.5px,color:#faf5ff,font-size:16px,font-weight:bold;` |
| `cpNodes` | Control plane, system pods, core engine | `#34d399` | `#ecfdf5` | `classDef cpNodes fill:none,stroke:#34d399,stroke-width:1.5px,color:#ecfdf5,font-size:15px;` |
| `workerNodes` | Worker nodes, EC2 compute, scaling | `#fbbf24` | `#fffbeb` | `classDef workerNodes fill:none,stroke:#fbbf24,stroke-width:1.5px,color:#fffbeb,font-size:15px;` |
| `appNodes` | Application pods, microservices | `#22d3ee` | `#ecfeff` | `classDef appNodes fill:none,stroke:#22d3ee,stroke-width:1.5px,color:#ecfeff,font-size:15px;` |
| `dataNodes` | RDS, EFS, S3, persistent databases | `#a78bfa` | `#f5f3ff` | `classDef dataNodes fill:none,stroke:#a78bfa,stroke-width:1.5px,color:#f5f3ff,font-size:15px;` |
| `networkNodes` | VPC, NAT, Route 53, WAF, CNI, routing | `#38bdf8` | `#f0f9ff` | `classDef networkNodes fill:none,stroke:#38bdf8,stroke-width:1.5px,color:#f0f9ff,font-size:15px;` |
| `securityNodes` | IAM, SG, Bastion, NetworkPolicy, KMS | `#fb923c` | `#fff7ed` | `classDef securityNodes fill:none,stroke:#fb923c,stroke-width:1.5px,color:#fff7ed,font-size:15px;` |
| `observeNodes` | Hubble, Prometheus, CloudWatch, logs | `#2dd4bf` | `#f0fdfa` | `classDef observeNodes fill:none,stroke:#2dd4bf,stroke-width:1.5px,color:#f0fdfa,font-size:15px;` |
| `queueNodes` | Kafka, SQS, SNS, event buses | `#f472b6` | `#fdf2f8` | `classDef queueNodes fill:none,stroke:#f472b6,stroke-width:1.5px,color:#fdf2f8,font-size:15px;` |
| `cacheNodes` | Redis, Memcached, in-memory cache | `#818cf8` | `#eef2ff` | `classDef cacheNodes fill:none,stroke:#818cf8,stroke-width:1.5px,color:#eef2ff,font-size:15px;` |
| `cicdNodes` | CI/CD pipelines, ArgoCD, registries | `#a3e635` | `#f7fee7` | `classDef cicdNodes fill:none,stroke:#a3e635,stroke-width:1.5px,color:#f7fee7,font-size:15px;` |
| `alertNodes` | Alerts, drops, DLQ, error paths | `#f87171` | `#fef2f2` | `classDef alertNodes fill:none,stroke:#f87171,stroke-width:1.5px,color:#fef2f2,font-size:15px;` |
| `externalNodes` | Third-party SaaS, on-prem, external | `#94a3b8` | `#f8fafc` | `classDef externalNodes fill:none,stroke:#94a3b8,stroke-width:1.5px,color:#f8fafc,font-size:15px;` |
| `dnsNodes` | CoreDNS, DNS resolvers | `#67e8f9` | `#ecfeff` | `classDef dnsNodes fill:none,stroke:#67e8f9,stroke-width:1.5px,color:#ecfeff,font-size:15px;` |
| `meshNodes` | Service mesh, sidecars, Envoy | `#e879f9` | `#fdf4ff` | `classDef meshNodes fill:none,stroke:#e879f9,stroke-width:1.5px,color:#fdf4ff,font-size:15px;` |
| `mlNodes` | AI/ML inference, GPU workloads | `#facc15` | `#fefce8` | `classDef mlNodes fill:none,stroke:#facc15,stroke-width:1.5px,color:#fefce8,font-size:15px;` |
| `configNodes` | ConfigMaps, Secrets, Parameter Store | `#cbd5e1` | `#f8fafc` | `classDef configNodes fill:none,stroke:#cbd5e1,stroke-width:1.5px,color:#f8fafc,font-size:15px;` |

### Subgraph Boundary Styles

- **Solid infrastructure boundary** (VPC, Control Plane, Subnets, Cluster, Region):
  `style <ID> fill:none,stroke:#475569,stroke-width:1.5px,color:#f8fafc,font-size:16px,font-weight:bold;`
- **Dashed logical boundary** (Availability Zones, Namespaces, Trust Zones, Logical Pillars):
  `style <ID> fill:none,stroke:#334155,stroke-width:1.5px,stroke-dasharray:5 5,color:#94a3b8,font-size:16px;`

### Complete Reference Flowchart Example

```mermaid
%%{init: {
  'theme': 'base',
  'flowchart': {
    'curve': 'basis',
    'nodeSpacing': 25,
    'rankSpacing': 35,
    'padding': 12,
    'htmlLabels': false,
    'useMaxWidth': false
  },
  'themeVariables': {
    'fontFamily': 'ui-monospace,SFMono-Regular,Menlo,Consolas,monospace',
    'primaryTextColor': '#f8fafc',
    'textColor': '#f8fafc',
    'titleColor': '#f8fafc',
    'lineColor': '#38bdf8',
    'edgeLabelBackground': '#0f172a'
  }
}}%%
flowchart TB
    %% 1. Subgraph Hierarchies & Node Declarations
    CLIENT(["Internet / Client"])
    LB["ALB / Ingress"]

    subgraph VPC ["AWS VPC"]
        direction TB
        subgraph PRIV ["Private Subnets"]
            direction LR
            APP["Application Pods<br/>Port 8080"]
            SYS["System Pods<br/>CoreDNS / CNI"]
        end
        DB[("RDS PostgreSQL<br/>TCP 5432")]
    end

    %% 2. Link Declarations (sequence order strictly indexes linkStyle)
    CLIENT -->|HTTPS| LB
    LB -->|forward| APP
    APP -->|SQL query| DB
    SYS -->|resolve| APP

    %% 3. Base & Class Definitions
    classDef default fill:none,stroke-width:1.5px,font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace,font-size:15px;
    classDef userNode fill:none,stroke:#60a5fa,stroke-width:1.5px,color:#eff6ff,font-size:16px,font-weight:bold;
    classDef apiNode fill:none,stroke:#c084fc,stroke-width:1.5px,color:#faf5ff,font-size:16px,font-weight:bold;
    classDef cpNodes fill:none,stroke:#34d399,stroke-width:1.5px,color:#ecfdf5,font-size:15px;
    classDef appNodes fill:none,stroke:#22d3ee,stroke-width:1.5px,color:#ecfeff,font-size:15px;
    classDef dataNodes fill:none,stroke:#a78bfa,stroke-width:1.5px,color:#f5f3ff,font-size:15px;

    %% 4. Assign Classes to Nodes
    class CLIENT userNode;
    class LB apiNode;
    class SYS cpNodes;
    class APP appNodes;
    class DB dataNodes;

    %% 5. Subgraph Boundary Styles
    style VPC fill:none,stroke:#475569,stroke-width:1.5px,color:#f8fafc,font-size:16px,font-weight:bold;
    style PRIV fill:none,stroke:#334155,stroke-width:1.5px,stroke-dasharray:5 5,color:#94a3b8,font-size:16px;

    %% 6. Edge Styling (colored by source node)
    linkStyle 0 stroke:#60a5fa,stroke-width:2px;
    linkStyle 1 stroke:#c084fc,stroke-width:2px;
    linkStyle 2 stroke:#22d3ee,stroke-width:2px;
    linkStyle 3 stroke:#34d399,stroke-width:2px;
```

### Dark-Transparent Sequence Diagram Variant

For packet flows, handshakes, and request-response lifecycles, use `sequenceDiagram` with `autonumber` and this exact dark-transparent theme block:

```mermaid
%%{init: {
  'theme': 'base',
  'sequence': {
    'mirrorActors': false,
    'bottomMarginAdj': 2,
    'actorFontSize': 12,
    'noteFontSize': 11,
    'messageFontSize': 11,
    'width': 120,
    'height': 32,
    'boxMargin': 6,
    'actorMargin': 30,
    'messageMargin': 22,
    'useMaxWidth': false
  },
  'themeVariables': {
    'actorBkg': 'transparent',
    'actorBorder': '#22d3ee',
    'actorTextColor': '#f8fafc',
    'actorLineColor': '#475569',
    'signalColor': '#38bdf8',
    'signalTextColor': '#e2e8f0',
    'labelBoxBkgColor': 'transparent',
    'labelBoxBorderColor': '#475569',
    'labelTextColor': '#f8fafc',
    'noteBkgColor': 'transparent',
    'noteBorderColor': '#a78bfa',
    'noteTextColor': '#f8fafc',
    'activationBkgColor': '#111827',
    'activationBorderColor': '#10b981',
    'sequenceNumberColor': '#0f172a'
  }
}}%%
sequenceDiagram
    autonumber
    participant App as Application Pod
    participant CNI as VPC CNI / Datapath
    participant VPC as VPC Security & Routes
    participant DB as RDS PostgreSQL

    App->>+CNI: TCP SYN (port 5432)
    CNI->>+VPC: Forward via Pod Network
    Note over VPC: Apply NACLs & Security Groups
    VPC->>+DB: Deliver Packet if Permitted
    DB-->>-VPC: TCP SYN-ACK
    VPC-->>-CNI: Return Packet
    CNI-->>-App: Connection Established
```

---

## 8. Final Pre-Output Quality Checklist

Before delivering any Obsidian note, verify every item below:

1. Top title uses `# `; major sections use `#### <N>. `; all sub-sections (`19.1`, `A.`, `Option A`, `Scenario A`, conceptual sub-headers) and questions (`Q1.`, `Q2.`) use `##### `.
2. Zero instances of `##`, `###`, `**bold**`, `__bold__`, `*italics*`, `---`, or `>` blockquotes exist in the note.
3. Zero blank lines after headings, between paragraphs, around lists, and around standard code blocks.
4. Exactly 1 blank line before every table and 0 blank lines after every table; all tables use unpadded `|Col1|Col2|` and `|---|---|`.
5. Every code block has an explicit language tag (`bash`, `yaml`, `json`, `hcl`, etc., or `css` when colorful highlighting is desired regardless of context).
6. Every `mermaid` block has 1 blank line before and after it, uses transparent `fill:none` styling, includes the dark-mode `%%{init}%%` directive, follows the 6-section structure, and indexes every `linkStyle` accurately (counting invisible `~~~` links).