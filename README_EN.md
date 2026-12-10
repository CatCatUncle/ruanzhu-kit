<div align="center">

# ruanzhu-kit

**Generate China software-copyright (软著) registration materials from your source tree — with page counts that never drift.**

[![test](https://github.com/CatCatUncle/ruanzhu-kit/actions/workflows/test.yml/badge.svg)](https://github.com/CatCatUncle/ruanzhu-kit/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Node >= 18](https://img.shields.io/badge/node-%3E%3D18-339933?logo=node.js&logoColor=white)](package.json)
[![Zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)](package.json)
[![Claude Skill](https://img.shields.io/badge/Claude-Skill-D97757)](SKILL.md)

[中文](README.md) · **English**

</div>

> [!IMPORTANT]
> ### 🤝 Best used with [OpenWorkBuddy](https://github.com/CatCatUncle/openworkbuddy)
>
> **[OpenWorkBuddy](https://github.com/CatCatUncle/openworkbuddy) — the best local, open-source AI office agent.** It runs on your own machine, plans and does the work,
> and hands you real PPTX / DOCX / XLSX / HTML files. Works with DeepSeek, Qwen, Doubao, Claude or Ollama.
>
> - 🏢 **Built for on-prem enterprise deployment** — data stays on your machine / intranet; Docker one-command deploy
> - 🛠️ **Commercial use & custom development** — free for personal use; commercial licenses available for companies
> - 🧩 **ruanzhu-kit is an OpenWorkBuddy skill** — drop it into `skills/` and just ask for the 软著 materials
>
> ⭐ **If this helps, please star both [ruanzhu-kit](https://github.com/CatCatUncle/ruanzhu-kit) and [OpenWorkBuddy](https://github.com/CatCatUncle/openworkbuddy).**

Registering software copyright in China (with the Copyright Protection Center of China, CPCC) requires a
source-code PDF: if your code runs longer than 60 pages you submit **the first 30 and the last 30 pages**,
at no fewer than 50 lines per page, with the software name and version in every page header.
Laying this out in Word is fragile — page counts shift with fonts, versions and printer drivers, and one
drifted page means redoing the whole package.

`ruanzhu-kit` computes every page break **before** rendering (accounting for wrapped long lines and
double-width CJK characters), renders with headless Chrome, then reads the PDF back to verify page
count, cover, the omission-note page, headers and page numbers.

![Output preview](docs/preview.png)


> [!WARNING]
> **Write the manual and form descriptions yourself.** Since 2026 the application requires a handwritten, signed
> declaration that the software was developed by people and that **no AI was used to write the code, the documents,
> or the application materials**; a false declaration carries credit-blacklist and legal consequences. AI-written
> manuals also tend to describe features the software does not have, which gets applications rejected.
> The ruanzhu-kit CLI calls **no AI model**: it only collects sources, paginates, adds headers and page numbers,
> counts lines and pages, and checks field lengths. Do not file projects that were written with AI.

## Quick start

Requires Node 18+ and Chrome / Chromium / Edge 131+ (`CHROME_PATH` to override).

```bash
cd your-project
npx github:CatCatUncle/ruanzhu-kit init    # writes ruanzhu.config.json + a manual skeleton
npx github:CatCatUncle/ruanzhu-kit count   # which files, how many lines, how many pages
npx github:CatCatUncle/ruanzhu-kit all     # both PDFs + a form checklist, then self-checks
```

## What you get

| File | Purpose |
|---|---|
| `①程序鉴别材料_…pdf` | Source-code material: cover + first 30 pages + omission note + last 30 pages (62 pages) |
| `②文档鉴别材料_…pdf` | User manual rendered from `说明书.md` |
| `表单填写清单.md` | Copy-paste values for all ten online form fields: environment fields auto-filled from your machine and dependencies, length checks, and a plain-language check that flags boilerplate phrasing |

## Use it as an AI agent skill

### Try online in your browser

If you want to try the `SKILL.md` Word-template workflow right away without cloning or packing locally, you can [open the Software Copyright Template Filling workspace online](https://socialistic.ai/en/skill/ruanzhu-kit-36c7ce?utm_source=github&utm_medium=readme&utm_campaign=20261208-gov-doc-application-prep&utm_content=hyperlink) with no account or API key required. Exporting PDF from `.doc` templates requires document-editing support, while the zero-dependency Node CLI above requires Node 18+ and Chrome/Chromium 131+. Write the manual and form descriptions yourself.

[![Try Software Copyright Template Filling and Export on Socialistic](https://socialistic.ai/api/embed/ruanzhu-kit-36c7ce?lang=en)](https://socialistic.ai/en/skill/ruanzhu-kit-36c7ce?utm_source=github&utm_medium=readme&utm_campaign=20261208-gov-doc-application-prep&utm_content=badge)

For platforms limited to two directory levels, run `npm run pack:skill` and upload
`../ruanzhu-kit.skill.zip`. It contains `SKILL.md` at the ZIP root, the two original Word templates, and
helpers for filling them in WPS/Word before exporting PDF, with at most one directory below the root. Use
`npm run pack:skill -- /path/to/ruanzhu-kit.skill.zip` to choose an output path.
The GitHub source ZIP and repository-root URL also include nested GitHub workflow
and issue-template directories; use the skill ZIP on strict importers.

[`SKILL.md`](SKILL.md) follows the common agent-skill format (Claude Code, Claude Agent SDK):

```bash
git clone https://github.com/CatCatUncle/ruanzhu-kit.git ~/.claude/skills/ruanzhu-kit
```

Then ask your agent to fill the Word templates using your project details, source code, manual text and screenshots,
and export PDF through WPS/Word. Missing content is requested from you rather than drafted automatically.

## Disclaimer

This is a layout and counting tool, not legal advice. Check the copyright owner, code volume and supporting
documents yourself before submitting; [CPCC](https://register.ccopyright.com.cn/) rules prevail.

## About the author

Former big-tech Agent engineer. AI solutions delivered for cross-border e-commerce, manufacturing, AI startups,
private-equity funds, consumer-goods leaders and state-owned enterprises — corporate AI training, private
deployment, industry agents, AI search optimization (GEO) and Agent project delivery. Based in Shenzhen.

> [!IMPORTANT]
> ## 🚀 We take on enterprise FDE (Forward Deployed Engineering) and AI delivery projects
>
> - **FDE on-site engineering** — take agents from demo to production that people actually use
> - **Private / on-prem deployment** of OpenWorkBuddy and other agents
> - **Industry agents**, **custom Agent development**, **corporate AI training**, **AI search optimization (GEO)**
>
> ### 📮 Email: **[contact@aijentra.com](mailto:contact@aijentra.com)**

If this saved you a redo, please ⭐ **[ruanzhu-kit](https://github.com/CatCatUncle/ruanzhu-kit)** and **[OpenWorkBuddy](https://github.com/CatCatUncle/openworkbuddy)** — it helps others find them.

MIT License.
