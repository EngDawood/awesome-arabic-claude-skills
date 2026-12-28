# Awesome Arabic Claude Skills 🌟

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Auto-Sync Catalog](https://github.com/EngDawood/awesome-arabic-claude-skills/actions/workflows/sync-skills.yml/badge.svg)](https://github.com/EngDawood/awesome-arabic-claude-skills/actions/workflows/sync-skills.yml)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**English | [العربية](README.md)**

> A curated directory and open-source skill library for Claude Code and AI agents, built for the Arabic language: RTL localization, subtitling, and NLP.

---

## Table of Contents
- [Overview](#overview)
- [Installation & Usage](#installation--usage)
- [Auto-Synced Skills Catalog](#auto-synced-skills-catalog)
- [Claude Code Slash Commands](#claude-code-slash-commands)
- [Arabic MCP Servers & Tools](#arabic-mcp-servers--tools)
- [GitHub Actions Automation](#github-actions-automation)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

**Claude Skills** extend an AI model with specialized context and working rules. This repository provides:
1. **Native skills** ready to use from the `skills/` folder.
2. **A curated catalog and registry** of Arabic skills, repositories, and MCP servers from the community.
3. **Auto-sync via GitHub Actions** that validates skills and keeps the catalogs and the `skills.json` registry up to date.

---

## Installation & Usage

### 1. Install a specific skill with `npx skills`
You can install any skill from this repository into your project or system-wide:
```bash
npx skills add EngDawood/awesome-arabic-claude-skills --skill arabic-subtitling
```

### 2. Manual install with Claude Code
Copy the skill folder you need from `skills/` into your project's Claude skills folder:
```bash
mkdir -p .claude/skills && cp -r /path/to/awesome-arabic-claude-skills/skills/arabic-localization-rtl .claude/skills/
```

Or add it to your global Claude settings:
- **Linux / macOS**: `~/.claude/skills/`
- **Windows**: `%USERPROFILE%\.claude\skills\`

### 3. Install as a Claude Code plugin
This repository is a Claude Code plugin marketplace, and every skill in it is its own plugin. Inside Claude Code:
```
/plugin marketplace add EngDawood/awesome-arabic-claude-skills
/plugin install doc-to-word-rtl@awesome-arabic-claude-skills
```
To browse every plugin, run `/plugin` and open the Discover tab. `.claude-plugin/marketplace.json` is generated from the skills catalog, so a new skill appears in the marketplace without manual edits.

---

## Auto-Synced Skills Catalog

This table and the `skills.json` registry are updated automatically by GitHub Actions whenever a skill is added or changed.

<!-- SKILLS_TABLE_START -->

| Skill | Owner | Category | Description | Install / Link |
| :--- | :--- | :--- | :--- | :--- |
| **[arabic-docx](https://github.com/EngDawood/claude-doc-to-docx-arabic/tree/main/skills/arabic-docx)**<br>تحويل مستندات Claude إلى ورد (عربي RTL و APA) *(Synced from GitHub)* | [@EngDawood](https://github.com/EngDawood) | `Documents & Academic Writing` | Builds Arabic right-to-left Word .docx files (Saudi thesis house style; English in APA 7), from a Claude Doc or written directly. Use for Claude Doc to Word (تحويل المستند إلى ورد), a Word file with no Claude Doc (docx مباشرة), or a formal report with cover and contents (غلاف + فهرس). | `npx skills add EngDawood/claude-doc-to-docx-arabic --skill arabic-docx` |
| **[arabic-localization-rtl](https://github.com/EngDawood/awesome-arabic-claude-skills/tree/main/skills/arabic-localization-rtl)**<br>تعريب البرمجيات وهندسة واجهات RTL *(Native)* | [@EngDawood](https://github.com/EngDawood) | `Software & RTL Engineering` | Guide Arabic software localization, RTL layout adaptation, bidirectional text (BiDi) handling, Arabic typography, and pluralization. Use when building or refactoring UI components for Arabic, adapting CSS/Tailwind for RTL, handling mixed Arabic/English strings, or configuring i18next/Intl for Arabic locales (ar-SA, ar-EG, ar). | `npx skills add EngDawood/awesome-arabic-claude-skills --skill arabic-localization-rtl` |
| **[arabic-rtl-docs](https://github.com/muhmoosa/claude-arabic-docs)**<br>*(Synced from GitHub)* | [@muhmoosa](https://github.com/muhmoosa) | `General` | Produce and fix right-to-left (RTL) Word documents (.docx) and PDFs in Arabic, Hebrew, Persian, Urdu and other RTL scripts so they render correctly in Microsoft Word on Windows and Mac, Google Docs, and LibreOffice on Linux. Use whenever a document is in an RTL language or mixes RTL prose with Latin tokens (IBANs, URLs, emails, numbers), whenever docx-js, python-docx or pandoc output or a PDF contains RTL text, and whenever an RTL document shows left-aligned headings or paragraphs, reversed table columns, flipped lists, wrong font, lost bold or wrong size in Word, Google Docs or a PDF. Trigger on "اكتب", "خطاب", "تقرير عربي", "بالعربي", "Arabic letter", "RTL report", "Arabic PDF", "Hebrew document", "Persian", or a message written mostly in an RTL script. | `npx skills add muhmoosa/claude-arabic-docs` |
| **[arabic-subtitling](https://github.com/EngDawood/arabic-video-subtitles-skill/tree/main/skills/arabic-subtitling-guidelines)**<br>معايير الترجمة المرئية والتفريغ العربي (Netflix TTSG) *(Synced from GitHub)* | [@EngDawood](https://github.com/EngDawood) | `Media & Localization` | Guidelines and QC tooling for adding Arabic subtitles or captions to video - Arabic-to-Arabic captions (transcription, SDH) and translated subtitles (English or other language into Modern Standard Arabic). Covers Netflix Timed Text Style Guide rules (42 chars/line, 2 lines, reading speed, timing/gaps/shot changes, numbers, quotes, ellipses, diacritics, songs, forced narratives), translation strategies for cultural references, and an SRT/VTT checker script. Use this skill whenever the user wants Arabic subtitles, captions, ترجمة فيديو, ترجمة مرئية, تفريغ نصي, تسميات توضيحية, SRT/VTT/TTML files, burning captions into a video, translating a video transcript to Arabic, or reviewing/fixing existing Arabic subtitles - even if they never say "Netflix" or "style guide". | `npx skills add EngDawood/arabic-video-subtitles-skill --skill arabic-subtitling-guidelines` |
| **[content-translation](https://github.com/akii-technologies-ltd/akii-seo-ai-search-optimizer/tree/main/skills/content-translation)**<br>توطين المحتوى العربي لمحركات البحث *(Synced from GitHub)* | [@akii-technologies-ltd](https://github.com/akii-technologies-ltd) | `Media & Localization` | Translate and localize content for international SEO. Use when the user asks to "translate content", "localize my site", "multilingual SEO", "translate to <language>", "international SEO", "hreflang", "multi-language website", "global content strategy", or wants to expand to new markets. | `npx skills add akii-technologies-ltd/akii-seo-ai-search-optimizer --skill content-translation` |
| **[doc-to-word-rtl](https://github.com/EngDawood/awesome-arabic-claude-skills/tree/main/skills/doc-to-word-rtl)**<br>تحويل مستندات Claude إلى ورد (عربي RTL و APA) *(Native)* | [@EngDawood](https://github.com/EngDawood) | `Documents & Academic Writing` | Exports a Claude Doc (claude.ai artifact link) to a Word .docx, Arabic docs in a right-to-left Saudi thesis house style and English docs in APA 7. Use when asked to turn a Claude Doc into Word, docx, ملف وورد or تحويل المستند إلى ورد. Also read for a formal Arabic Word report with a cover page, table of contents and APA references (docx فورمال, غلاف + فهرس). | `npx skills add EngDawood/awesome-arabic-claude-skills --skill doc-to-word-rtl` |
| **[humanpen](https://github.com/humanpen/humanpen-skill)**<br>HumanPen — أنسنة مستندات DOCX/PPTX وإعادة صياغتها بلغة المستند الأصلية (35 لغة، منها العربية) *(Synced from GitHub)* | [@humanpen](https://github.com/humanpen) | `Documents & Academic Writing` | Humanize document files with HumanPen to lower their AI-detection score. Rewrite a whole .docx/.pptx, or only the passages a Turnitin/iThenticate AI report flagged, while keeping every fact, number, citation, table and formula intact. Also converts citations to one style (APA, MLA, IEEE, GB/T 7714), condenses a document to a word budget, and translates while preserving layout. Use when the user points at a document FILE (.docx/.pptx; translate also takes .pdf/.xlsx/.epub/.html/.txt) or such an AI report and wants any of these; not for text pasted into chat. Also hands a whole research, data analysis or writing task, with its files, to HumanPen's cloud agents (`project` commands). | `npx skills add humanpen/humanpen-skill` |
| **[presentation](https://github.com/karem505/karem-arabic-presentation/tree/master/skills/presentation)**<br>*(Synced from GitHub)* | [@karem505](https://github.com/karem505) | `General` | Convert any content (markdown, text, documents, research) into stunning single-file HTML presentations with full Arabic support, SVG icons, beautiful animations, and motion graphics. Use when creating slideshows, converting documents to presentations, or building visual content. | `npx skills add karem505/karem-arabic-presentation --skill presentation` |
| **[video-caption-mcp](https://github.com/EngDawood/video-caption/tree/main/skills/video-caption-mcp)**<br>*(Synced from GitHub)* | [@EngDawood](https://github.com/EngDawood) | `General` | This skill should be used when the user asks to "caption this video", "burn subtitles into this TikTok", "translate this reel", "add Arabic captions to this video", "subtitle this YouTube short", "change the caption font", "fix this caption line", asks how to connect to or use the video-caption MCP server, or mentions its tools by name (submit_job, job_status, get_output, cancel_job, restyle_job, fix_script). Covers connecting to the /mcp endpoint, submitting a caption job, polling it, returning the finished download link, and restyling, correcting or stopping a job. | `npx skills add EngDawood/video-caption --skill video-caption-mcp` |

<!-- SKILLS_TABLE_END -->

---

## Claude Code Slash Commands

Skills include slash commands you can call directly inside Claude Code:

<!-- COMMANDS_TABLE_START -->

*No custom commands yet.*

<!-- COMMANDS_TABLE_END -->

---

## Arabic MCP Servers & Tools

Model Context Protocol (MCP) servers and tools that support Arabic content and research.

| Tool / Server | Description | Link |
| :--- | :--- | :--- |
| **Arabic Scholar MCP** | MCP server for academic research, textual verification, and access to heritage and Islamic sources | [Repository](https://github.com/EngDawood/arabic-scholar-mcp-server) |
| **Arabic Video Subtitles Skill** | Standards and rules for Arabic subtitling and transcription (Netflix TTSG) | [Repository](https://github.com/EngDawood/arabic-video-subtitles-skill) |
| **Health Vietnam** | 15-language clinical reference & tools (full RTL Arabic edition at `healthvietnam.com/ar`), zero-auth remote MCP server (`https://healthvietnam.com/mcp`, 12 read-only tools: 60 browser-private calculators, 52 health quizzes across 28 specialties, 134,700+ medical facilities), and 5 `SKILL.md` skills (`CC-BY-4.0`, Zero-PHI) | [Repository](https://github.com/healthvietnam/healthvietnam.com) |
| **Thmanyah Font Web** | Web package for the Thmanyah fonts and modern Arabic typography | [Repository](https://github.com/EngDawood/thmanyah-font-web) |

---

## GitHub Actions Automation

The repository has a full automation setup for adding and updating skills:
- **Validation**: checks that every `SKILL.md` has valid YAML frontmatter, a description of at most 1024 characters, and trigger criteria.
- **`skills.json` registry**: generates a structured JSON file that external tools and CLIs can read.
- **README updates**: injects native and external skills from `sources.json` into the catalog table above. Both `README.md` and `README.en.md` are generated from the same data.
- **Adding skills via Issues and PRs**: once a contribution is approved, the workflow syncs its content right away.

---

## Contributing

Contributions from the Arabic and global community are welcome.
- To add a new skill, open a [Pull Request](CONTRIBUTING.md) or send your suggestion with the [skill form](../../issues/new?template=submit_skill.yml).
- For details, see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

This project is licensed under the **MIT** license. See [LICENSE](LICENSE) for details.
