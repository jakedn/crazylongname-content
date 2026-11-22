---
title: "Mermaid diagrams added to my website"
date: 2026-11-22
permalink: "/notes/2026-11-22-mermaid-diagrams-added-to-my-website/"
description: "Testing out mermaid diagrams in markdown."
---
I just discovered mermaid diagrams; you can write formatted text in markdown files that will render into flowcharts like so (Ai assisted flowchart):
```mermaid
flowchart LR
    A[✍️ Write Mermaid code] --> B[💾 Save to markdown file]
    B --> C[⚙️ Run Mermaid renderer]
    C --> D[👀 See the chart]
```

Or I can make a chart representing the stack of my website:
```mermaid

block-beta

columns 1

content["Markdown content"]

space

block:build

columns 3

node["Node.js"]

eleventy["Eleventy + Liquid"]

tailwind["Tailwind CSS"]

end

space

cloudflare["Cloudflare"]

  

content --> build

build --> cloudflare

```


An hour or two with Claude allowed me to add this functionality to my website.
It is amazing what can be achieved nowadays with these tools!