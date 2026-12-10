<div align="center">

# ruanzhu-kit

**中国软著登记材料生成器 —— 源码进去，页数一页不差的 PDF 出来**

[![GitHub stars](https://img.shields.io/github/stars/CatCatUncle/ruanzhu-kit?style=social)](https://github.com/CatCatUncle/ruanzhu-kit/stargazers)
[![test](https://github.com/CatCatUncle/ruanzhu-kit/actions/workflows/test.yml/badge.svg)](https://github.com/CatCatUncle/ruanzhu-kit/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Node >= 18](https://img.shields.io/badge/node-%3E%3D18-339933?logo=node.js&logoColor=white)](package.json)
[![Zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)](package.json)
[![Claude Skill](https://img.shields.io/badge/Claude-Skill-D97757)](SKILL.md)

一条命令出齐 **程序鉴别材料 PDF + 说明书 PDF + 在线表单填写清单**，<br>
不装 Word、不拼页码、不怕页数漂移。

**中文** · [English](README_EN.md)

[三分钟跑通](#-三分钟跑通) · [分页原理](#-分页是怎么算的) · [当 AI 技能用](#-当-ai-技能用) · [避坑清单](#️-别踩的坑) · [**企业 FDE 合作**](#-关于作者--合作)

<b>🤝 推荐搭配 <a href="https://github.com/CatCatUncle/openworkbuddy">OpenWorkBuddy</a> 使用 —— 最好用的本地开源 AI 办公 Agent</b><br>
<sub>🏢 企业 FDE 驻场 / Agent 落地 / 私有化部署合作 → <a href="mailto:contact@aijentra.com"><b>contact@aijentra.com</b></a></sub>

</div>

> [!IMPORTANT]
> ### 🤝 推荐搭配 [OpenWorkBuddy](https://github.com/CatCatUncle/openworkbuddy) 一起用
>
> **[OpenWorkBuddy](https://github.com/CatCatUncle/openworkbuddy) —— 最好用的本地开源 AI 办公 Agent。** 跑在你自己电脑上，说一句话，它自己规划、动手、验收，
> 把 PPT / Word / Excel / 网页直接落到硬盘上；DeepSeek、通义千问、豆包、Claude、Ollama 都能接。
>
> - 🏢 **适合企业本地部署**：数据不出本机 / 内网，支持 Docker 一键部署
> - 🛠️ **支持商用二次开发**：个人免费，企业商用与二次开发提供商业授权
> - 🧩 **本仓库就是它的技能**：把 ruanzhu-kit 放进 OpenWorkBuddy 的 `skills/`，说一句「帮我准备这个项目的软著材料」，清点、分页、排版、核页数这些机械活自动做完
>
> 👉 **[github.com/CatCatUncle/openworkbuddy](https://github.com/CatCatUncle/openworkbuddy)** [![OpenWorkBuddy stars](https://img.shields.io/github/stars/CatCatUncle/openworkbuddy?style=social)](https://github.com/CatCatUncle/openworkbuddy/stargazers)

> Generates a complete Chinese software-copyright (软著) registration package from a
> source tree: a page-exact source-code PDF, a manual PDF, and a copy-paste checklist
> for the online form. Plain Node, zero dependencies. Works as a Claude Code / Agent SDK skill.

> [!WARNING]
> ### ✍️ 说明书和表单，建议人工填写
>
> 2026 年起软著对 AI 管得明显严了：申请材料里要**手抄并签字**一段声明——本软件确系人的独立开发，
> **未使用 AI 开发编写代码、撰写文档或生成登记申请材料**。按申请表上的说法，声明失实会被记入失信名单，并承担相应法律责任。
>
> 另一方面，不同 AI 的水平差得很远，让 AI 代写的说明书和功能描述，常见的问题是写了软件里没有的功能、
> 截图和文字对不上、满篇套话，这些本身就是驳回的风险。所以我们的建议是：
>
> - **说明书、表单里的「开发目的」「面向行业」「主要功能」「技术特点」，请本人照着软件亲手写**
> - 本工具的命令行**不调用任何 AI 模型**，只做机械活：清点源码、按规定分页排版、加页眉页码、数行数、核页数、算字数
> - 用 AI 写出来的项目，别签这份声明；拿不准的，先问中国版权保护中心或专业律师
>
> 更多原因见[下文](#️-别踩的坑)。

> [!TIP]
> **⭐ 求一个 Star！** 如果它帮你省下了一次「页数不对、整份重做」，请给
> **[ruanzhu-kit](https://github.com/CatCatUncle/ruanzhu-kit)** 和 **[OpenWorkBuddy](https://github.com/CatCatUncle/openworkbuddy)** 都点一下 Star——
> 让下一个被软著和办公杂活折腾的人也能搜到它们。

```console
$ ruanzhu source
已生成 ruanzhu/out/①程序鉴别材料_源程序前30页后30页_示例项目.pdf

核验
  ✓ 页数                 实际 62 页，期望 62 页
  ✓ 封面                 示例项目管理系统V1.0源程序软件名称：示例项目管理系统V1.0版本号：V1.0
  ✓ 说明页在第 32 页     说明本软件源程序共103145行，按每页50行排版，共2132页。依据《计算机软件著作权登记办法》第
  ✓ 末页非空             region.setCenter(cp); } } }
```

10 万行代码、2132 页排版，交上去的是 62 页：封面 + 前 30 页 + 说明页 + 后 30 页。

<p align="center">
  <img src="docs/preview.png" alt="生成的程序鉴别材料：封面、带页眉页码的正文页、自动写的说明页、末页" width="100%">
  <br><sub>真实产出（拿 npm CLI 的公开源码跑的）：封面 → 正文页眉带软件名称和版本号、右上角页码 1–60 连续 → 自动写的说明页 → 末页</sub>
</p>

## 💡 为什么要有它

软著材料最麻烦的地方不是写，是**页数**。源程序超过 60 页只能交前连续 30 页 + 后连续 30 页，
而 Word 排版导出的 PDF 页数会随版本、字体、打印机驱动漂——同一份稿子在两台机器上能差出十几页，
一漂整份材料重做。这个工具在渲染之前就把每页装哪些行算死，出完再回读 PDF 数一遍页码。

| | 手工 Word 排版 | ruanzhu-kit |
|---|---|---|
| 页数 | 随字体、版本、打印驱动漂移 | 渲染前算死，出完回读 PDF 核验 |
| 超长代码行 | 折行把页面撑破，一页变两页 | 按折行后的行高单位计算 |
| 页眉页码 | 手动插，封面、说明页还得单独处理 | 每页页眉自动写软件名称和版本号，正文页码 1–60 连续 |
| 前 30 + 后 30 页 | 手动截取、手动插说明页 | 自动截取，自动写说明页（略去多少行） |
| 混进依赖/构建产物 | 常见，行数虚高被驳回 | `count` 一步把可疑文件列在最前面 |
| 表单「主要功能」字数 | 自己数 | 逐字段算字数，带校验 |
| 开发/运行环境六项 | 一项项自己想 | 按本机配置和项目依赖自动填好，核对即可 |
| 表单描述写成套话 | 「赋能」「一站式」审查员一眼看穿 | 你亲手写完，口吻检查帮你挑出套话和 Markdown 符号 |
| 依赖 | Word / WPS | Node 18+ 和一个 Chrome，**零 npm 依赖** |
| 命令行代劳 | — | 自带 `SKILL.md`，agent 可以替你敲命令；说明书和表单描述仍由你写 |

## 🚀 三分钟跑通

需要 Node 18+ 和 Chrome / Chromium / Edge 任一，版本 131 以上（页眉页码要用）；`CHROME_PATH` 可指定路径。

```bash
cd 你的项目
npx github:CatCatUncle/ruanzhu-kit init   # 生成 ruanzhu.config.json 和说明书骨架
```

嫌 `npx` 长就 clone 下来，后面用 `node 路径/bin/ruanzhu.mjs`，或者 `npm link` 之后直接叫 `ruanzhu`：

```bash
git clone https://github.com/CatCatUncle/ruanzhu-kit.git && cd ruanzhu-kit && npm link
```

打开 `ruanzhu.config.json`，把软件全称、著作权人、开发完成日期填准，然后：

```bash
ruanzhu count      # 先看清点到哪些文件、多少行、排版几页
```

接着**自己动手写两样东西**（工具只给骨架和写法，不替你写）：

1. `ruanzhu/说明书.md`：照着软件实际界面，一章章补完骨架里的 `……`，截图用真实运行界面
2. `ruanzhu.config.json` 的 `form`：开发/运行环境六项已按你的电脑和依赖预填，核对一下；
   开发目的、面向行业、主要功能、技术特点四项自己写，写法见 [`docs/form-fields.md`](docs/form-fields.md)

写完一起出：

```bash
ruanzhu all --doc  # 两份 PDF + 表单清单 + 可编辑的 .doc 留存件
```

`count` 这一步别跳。它会把收进材料的文件按行数列出来，`node_modules` 之外的脏东西
（构建产物、评测数据、运行期生成的文件）基本都在前十行里现形——行数虚高是驳回的高频原因。
看到不该进的，加进配置的 `exclude` / `excludeFiles` 再跑一次。

## 📦 它出的东西

| 文件 | 传到哪 |
|---|---|
| `①程序鉴别材料_源程序前30页后30页_<软件名>.pdf` | 「程序鉴别材料」栏 |
| `②文档鉴别材料_说明书_<软件名>.pdf` | 「文档鉴别材料」栏 |
| `表单填写清单.md` | 在线表单十项逐字段复制，带字数校验和口吻检查 |
| `<软件名>源程序.doc` / `<软件名>说明书.doc` | `--doc` 产出，留存和改字用 |

营业执照、权属证明这些「其他证明文件」得你自己准备。

## ⌨️ 命令

| 命令 | 作用 |
|---|---|
| `ruanzhu init` | 生成配置和说明书骨架（11 章固定结构） |
| `ruanzhu count` | 只统计，不出文件。核对文件清单用 |
| `ruanzhu source` | 出程序鉴别材料 PDF，并回读核验页数 |
| `ruanzhu manual` | 把 `说明书.md` 渲成文档鉴别材料 PDF |
| `ruanzhu form` | 出表单填写清单：环境类字段自动补，逐项算字数，挑套话 |
| `ruanzhu all` | 以上三样一起出，最后打一份自检清单 |

选项：`--doc` 同时出 Word 留存件，`--lines-per-page 60` 排密一点（默认 50，上限 66），
`--out <dir>` 换输出目录。

## 🧮 分页是怎么算的

一行 300 字符的代码在 A4 上会折成 4 行。按「行数」切页，超长行必然把页面撑破；
所以这里算的是**折行之后占几个行高单位**：

```
A4 纵向 210mm，左右各 2cm 边距  → 正文宽 481pt
Courier New 9pt，字符宽 0.6em   → 每行 89 个字符（中文算 2 个）
正文高 728pt ÷ 行高 11pt        → 每页最多 66 行，默认排 50 行
```

每一行先算出占几个单位，累加到 50 就换页，分页点用 `page-break-after` 钉死，
再交给 Chrome 无头模式渲染。页数在生成之前就是确定的。

页眉（软件名称 + 版本号）和右上角页码放在 CSS `@page` 的页边距里，不占正文高度，
所以加了页眉也不影响每页行数。封面和说明页不出页眉、不计页码，正文页码是连续的 1–60。

超过 60 页的项目取**整份源程序的前 30 页和最后 30 页**，中间插一页说明页写清略去多少行——
注意不是「把源码对半分再各凑 30 页」，那样代码量一大每页会被撑到几百行。
成品是 62 页：封面 1 + 前 30 + 说明页 1 + 后 30。

核心实现在 [`lib/paginate.mjs`](lib/paginate.mjs)，七十来行，可以单独拿走用。

## 🤖 当 AI 技能用

### 在线直接试用

如果暂时不在本地搭环境或手动打包，可以直接[在线打开软著模板填写与导出工作区](https://socialistic.ai/zh/skill/ruanzhu-kit-36c7ce?utm_source=github&utm_medium=readme&utm_campaign=20261208-gov-doc-application-prep&utm_content=hyperlink)，免账号与 API 密钥即可上传源码和 Word 模板核对材料。需要说明：在线导出 PDF 仍依赖运行环境具备文档编辑能力；若改用上方的零依赖 Node CLI 路线，则需 Node 18+ 与 Chrome/Chromium 131+。工具不代写说明书与表单正文，提交前请结合[避坑清单](#️-别踩的坑)自行核对。

[![试用 软著模板填写与导出](https://socialistic.ai/api/embed/ruanzhu-kit-36c7ce?lang=zh)](https://socialistic.ai/zh/skill/ruanzhu-kit-36c7ce?utm_source=github&utm_medium=readme&utm_campaign=20261208-gov-doc-application-prep&utm_content=badge)

### 上传到只支持两级目录的 Skill 平台

在仓库目录运行：

```bash
npm run pack:skill
```

上传仓库旁生成的 `ruanzhu-kit.skill.zip`。ZIP 根目录直接包含 `SKILL.md`，
其余文件最多是 `templates/文件`、`docs/文件` 这样的两级结构。
也可以用 `npm run pack:skill -- /目标路径/ruanzhu-kit.skill.zip` 指定输出位置。

**Skill 默认流程是填 Word 模板，再通过 WPS／Word 导出 PDF。**
包内自带用户提供的源程序和使用说明书两份 `.doc` 原模板，以及模板位置说明和工作副本脚本。
只填已有的实际资料，不自动代写正文；保留模板排版，替换示例源码与截图后检查并导出。
原有命令行 HTML 渲染器仍可单独使用，不包含在这份模板 Skill 包中。

不要上传 GitHub 的源码 ZIP，或在严格限制层级的平台直接导入仓库根链接：
仓库中的 `.github/workflows/` 和 `.github/ISSUE_TEMPLATE/` 是 GitHub 管理配置，
会触发目录层级限制。打包命令只收集模板工作流所需文件，并检查资源层级。

### 本地安装

仓库根目录的 [`SKILL.md`](SKILL.md) 是给 AI agent 读的版本，用的是通用技能包格式
（Claude Code / Claude Agent SDK 都认）。clone 到技能目录即可：

```bash
git clone https://github.com/CatCatUncle/ruanzhu-kit.git ~/.claude/skills/ruanzhu-kit
```

**推荐**放进 [OpenWorkBuddy](https://github.com/CatCatUncle/openworkbuddy)（最好用的本地开源 AI 办公 Agent，跑在自己电脑上的
AI 办公助理）的 `skills/` 目录，让它来跑：

```bash
git clone https://github.com/CatCatUncle/ruanzhu-kit.git <OpenWorkBuddy 目录>/skills/ruanzhu-kit
```

装完直接说「用这套模板填写我的软著材料，再导出 PDF」，并提供软件资料、源码、正文和截图。
技能会打开 Word 工作副本填写，替换旧项目示例并核对排版，再从 WPS／Word 导出 PDF；
没有提供的正文先留给你补充，不自动代写。命令行生成器是另一种独立使用方式。

## ⚠️ 别踩的坑

| 坑 | 后果 |
|---|---|
| 用 Word 排版导 PDF | 页数漂移，整份重做 |
| 统计行数时混入依赖和构建产物 | 行数虚高，驳回 |
| 著作权人写简称 | 驳回。必须与营业执照/身份证一字不差 |
| 「开发该软件的操作系统」填成运行平台 | 逻辑矛盾。前者是你写代码用的系统 |
| 「软件的主要功能」少于 500 字 | 驳回。工具会替你数 |
| 公司申请缺权属证明 | 驳回。备《职务开发声明》或《著作权转让合同》 |
| 让 AI 代写说明书或表单描述 | 和手抄的「未使用 AI」声明冲突；AI 编出软件里没有的功能，也会被驳回 |
| 用 AI 写的代码去申请 | 同上，声明失实的后果落在申请人自己身上 |

字段逐项怎么措辞见 [`docs/form-fields.md`](docs/form-fields.md)，
大型项目的配置怎么写见 [`examples/large-project.md`](examples/large-project.md)。

## 📌 说明

这是个排版和清点工具，不是法律意见。材料能不能过审取决于你项目本身和审查员，
提交前请自己核对一遍著作权人、源程序量和证明文件。规则以
[中国版权保护中心](https://register.ccopyright.com.cn/)公布的为准。

## 🛠️ 开发

```bash
node test/run.mjs   # 24 项自测，最后两项会真的出一份 PDF，回读页数、页眉和页码
```

欢迎提 Issue 和 PR。**材料被驳回或要求补正了**，请用[「被驳回 / 补正了」模板](https://github.com/CatCatUncle/ruanzhu-kit/issues/new?template=rejected.yml)把原因贴上来——每一条都会变成下一版的自检项。表单字段有变化、某种语言的源码统计不准，也直接开 Issue。

## ⭐ Star History

如果这个项目对你有用，**请给 [ruanzhu-kit](https://github.com/CatCatUncle/ruanzhu-kit) 和 [OpenWorkBuddy](https://github.com/CatCatUncle/openworkbuddy) 一起点个 Star**，这是对开源作者最好的支持。

[![Star History Chart](https://api.star-history.com/svg?repos=CatCatUncle/ruanzhu-kit,CatCatUncle/openworkbuddy&type=Date)](https://star-history.com/#CatCatUncle/ruanzhu-kit&CatCatUncle/openworkbuddy&Date)

## 👋 关于作者 · 合作

前大厂 Agent 工程师，有丰富的 Agent 落地实践经验。

- ✔️ 服务过跨境电商、制造业、AI 初创、私募金融机构、消费品巨头、国央企等客户的 AI 解决方案
- ✔️ 企业 AI 内训 ｜ 企业私有化部署 ｜ 行业智能体 ｜ AI 数字化全案 ｜ AI 搜索优化 ｜ Agent 项目落地

常驻深圳，欢迎前来交流和考察。

> [!IMPORTANT]
> ## 🚀 我们承接企业 FDE（驻场工程）与 AI 落地项目
>
> - **FDE 驻场工程**：工程师进驻企业，把 Agent 从 Demo 做到真正上线、真正有人用
> - **企业私有化部署**：OpenWorkBuddy 等 Agent 在企业内网落地，数据不出域
> - **行业智能体 / Agent 项目定制开发**、**企业 AI 内训**、**AI 数字化全案**、**AI 搜索优化（GEO）**
>
> ### 📮 直接发邮件：**[contact@aijentra.com](mailto:contact@aijentra.com)**

## 📄 License

[MIT](LICENSE)
