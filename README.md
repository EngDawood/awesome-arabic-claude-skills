# Awesome Arabic Claude Skills | مهارات كلود العربية 🌟

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Auto-Sync Catalog](https://github.com/arabic-ai-lab/awesome-arabic-claude-skills/actions/workflows/sync-skills.yml/badge.svg)](https://github.com/arabic-ai-lab/awesome-arabic-claude-skills/actions/workflows/sync-skills.yml)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Language: Arabic & English](https://img.shields.io/badge/Language-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9%20%7C%20English-blue.svg)](#)

**العربية | [English](README.en.md)**

> **قائمة مختارة ومكتبة مهارات مفتوحة المصدر لـ Claude Code ووكلاء الذكاء الاصطناعي، مخصصة للغة العربية، تعريب البرمجيات (RTL)، الترجمة المرئية، صياغة المحتوى، والمعالجة اللغوية.**  
> *A curated directory and open-source skill library for Claude Code and AI agents, specifically engineered for the Arabic language, RTL localization, subtitling, copywriting, and NLP.*

---

## الفهرس / Table of Contents
- [Awesome Arabic Claude Skills | مهارات كلود العربية 🌟](#awesome-arabic-claude-skills--مهارات-كلود-العربية-)
  - [الفهرس / Table of Contents](#الفهرس--table-of-contents)
  - [نظرة عامة / Overview](#نظرة-عامة--overview)
  - [طريقة التثبيت والاستخدام / Installation \& Usage](#طريقة-التثبيت-والاستخدام--installation--usage)
    - [1. تثبيت مهارة محددة عبر `npx skills` (Universal Skills)](#1-تثبيت-مهارة-محددة-عبر-npx-skills-universal-skills)
    - [2. التثبيت اليدوي مع Claude Code](#2-التثبيت-اليدوي-مع-claude-code)
    - [3. التثبيت كإضافة (Plugin) من متجر Claude Code](#3-التثبيت-كإضافة-plugin-من-متجر-claude-code)
  - [فهرس المهارات المحدث تلقائياً / Auto-Synced Skills Catalog](#فهرس-المهارات-المحدث-تلقائياً--auto-synced-skills-catalog)
  - [أوامر كلود السريعة / Claude Code Slash Commands](#أوامر-كلود-السريعة--claude-code-slash-commands)
  - [أدوات ومخدمات MCP عربية / Arabic MCP Servers \& Tools](#أدوات-ومخدمات-mcp-عربية--arabic-mcp-servers--tools)
  - [المزامنة التلقائية عبر GitHub Actions / GitHub Actions Automation](#المزامنة-التلقائية-عبر-github-actions--github-actions-automation)
  - [دليل المساهمة / Contributing](#دليل-المساهمة--contributing)
  - [الترخيص / License](#الترخيص--license)

---

## نظرة عامة / Overview

تتيح **مهارات كلود (Claude Skills)** توسيع قدرات نموذج الذكاء الاصطناعي بسياق متخصص وقواعد عمل دقيقة وتعليمات برمجية جاهزة. يهدف هذا المستودع إلى أن يكون المرجع العربي الأول لهذه المهارات، حيث يجمع بين:
1. **مهارات مدمجة (Native Built-in Skills)** جاهزة للاستخدام المباشر داخل مجلد `skills/`.
2. **فهرس متجدد (Curated Catalog & Registry)** لجميع المهارات والمستودعات ومخدمات MCP العربية في مجتمع المطورين.
3. **مزامنة تلقائية (Auto-Sync via GitHub Actions)** للتحقق من المهارات وتحديث الفهارس وسجل `skills.json` آلياً عند كل تحديث أو مساهمة.

---

## طريقة التثبيت والاستخدام / Installation & Usage

### 1. تثبيت مهارة محددة عبر `npx skills` (Universal Skills)
يمكنك تثبيت أي مهارة من هذا المستودع مباشرة في مشروعك أو على مستوى نظامك العام:
```bash
npx skills add arabic-ai-lab/awesome-arabic-claude-skills --skill arabic-subtitling
```

### 2. التثبيت اليدوي مع Claude Code
انسخ مجلد المهارة المطلوبة من `skills/` إلى مجلد مهارات كلود في مشروعك:
```bash
mkdir -p .claude/skills && cp -r /path/to/awesome-arabic-claude-skills/skills/arabic-localization-rtl .claude/skills/
```

أو أضفها إلى إعدادات كلود العامة في جهازك:
- **نظام لينكس / ماك**: `~/.claude/skills/`
- **نظام ويندوز**: `%USERPROFILE%\.gemini\config\skills\` أو `%USERPROFILE%\.claude\skills\`

### 3. التثبيت كإضافة (Plugin) من متجر Claude Code
المستودع متجر إضافات (Plugin Marketplace) لـ Claude Code، وكل مهارة فيه إضافة مستقلة تثبّتها وحدها. داخل Claude Code:
```
/plugin marketplace add arabic-ai-lab/awesome-arabic-claude-skills
/plugin install doc-to-word-rtl@awesome-arabic-claude-skills
```
ولعرض كل الإضافات المتاحة: `/plugin` ثم تبويب Discover. يُولَّد ملف `.claude-plugin/marketplace.json` تلقائياً من فهرس المهارات، فكل مهارة جديدة تظهر في المتجر دون تعديل يدوي.

---

## فهرس المهارات المحدث تلقائياً / Auto-Synced Skills Catalog

يتم تحديث هذا الجدول وسجل `skills.json` تلقائياً عبر GitHub Actions بمجرد إضافة أو تعديل أي مهارة.

<!-- SKILLS_TABLE_START -->

| المهارة (Skill) | المالك (Owner) | التصنيف (Category) | الوصف (Description) | التثبيت والاستخدام (Install / Link) |
| :--- | :--- | :--- | :--- | :--- |
| **[arabic-docx](https://github.com/arabic-ai-lab/claude-doc-to-docx-arabic/tree/main/skills/arabic-docx)**<br>تحويل مستندات Claude إلى ورد (عربي RTL و APA) *(مزامنة من GitHub / Synced)* | [@arabic-ai-lab](https://github.com/arabic-ai-lab) | `Documents & Academic Writing` | Builds Arabic right-to-left Word .docx files (Saudi thesis house style; English in APA 7), from a Claude Doc or written directly. Use for Claude Doc to Word (تحويل المستند إلى ورد), a Word file with no Claude Doc (docx مباشرة), or a formal report with cover and contents (غلاف + فهرس). | `npx skills add arabic-ai-lab/claude-doc-to-docx-arabic --skill arabic-docx` |
| **[arabic-localization-rtl](https://github.com/arabic-ai-lab/awesome-arabic-claude-skills/tree/main/skills/arabic-localization-rtl)**<br>تعريب البرمجيات وهندسة واجهات RTL *(مدمجة / Native)* | [@arabic-ai-lab](https://github.com/arabic-ai-lab) | `Software & RTL Engineering` | Guide Arabic software localization, RTL layout adaptation, bidirectional text (BiDi) handling, Arabic typography, and pluralization. Use when building or refactoring UI components for Arabic, adapting CSS/Tailwind for RTL, handling mixed Arabic/English strings, or configuring i18next/Intl for Arabic locales (ar-SA, ar-EG, ar). | `npx skills add arabic-ai-lab/awesome-arabic-claude-skills --skill arabic-localization-rtl` |
| **[arabic-rtl-docs](https://github.com/muhmoosa/claude-arabic-docs)**<br>arabic-rtl-docs *(مزامنة من GitHub / Synced)* | [@muhmoosa](https://github.com/muhmoosa) | `General` | Produce and fix right-to-left (RTL) Word documents (.docx) and PDFs in Arabic, Hebrew, Persian, Urdu and other RTL scripts so they render correctly in Microsoft Word on Windows and Mac, Google Docs, and LibreOffice on Linux. Use whenever a document is in an RTL language or mixes RTL prose with Latin tokens (IBANs, URLs, emails, numbers), whenever docx-js, python-docx or pandoc output or a PDF contains RTL text, and whenever an RTL document shows left-aligned headings or paragraphs, reversed table columns, flipped lists, wrong font, lost bold or wrong size in Word, Google Docs or a PDF. Trigger on "اكتب", "خطاب", "تقرير عربي", "بالعربي", "Arabic letter", "RTL report", "Arabic PDF", "Hebrew document", "Persian", or a message written mostly in an RTL script. | `npx skills add muhmoosa/claude-arabic-docs` |
| **[arabic-subtitling](https://github.com/arabic-ai-lab/arabic-video-subtitles-skill/tree/main/skills/arabic-subtitling-guidelines)**<br>معايير الترجمة المرئية والتفريغ العربي (Netflix TTSG) *(مزامنة من GitHub / Synced)* | [@arabic-ai-lab](https://github.com/arabic-ai-lab) | `Media & Localization` | Guidelines and QC tooling for adding Arabic subtitles or captions to video - Arabic-to-Arabic captions (transcription, SDH) and translated subtitles (English or other language into Modern Standard Arabic). Covers Netflix Timed Text Style Guide rules (42 chars/line, 2 lines, reading speed, timing/gaps/shot changes, numbers, quotes, ellipses, diacritics, songs, forced narratives), translation strategies for cultural references, and an SRT/VTT checker script. Use this skill whenever the user wants Arabic subtitles, captions, ترجمة فيديو, ترجمة مرئية, تفريغ نصي, تسميات توضيحية, SRT/VTT/TTML files, burning captions into a video, translating a video transcript to Arabic, or reviewing/fixing existing Arabic subtitles - even if they never say "Netflix" or "style guide". | `npx skills add arabic-ai-lab/arabic-video-subtitles-skill --skill arabic-subtitling-guidelines` |
| **[content-translation](https://github.com/akii-technologies-ltd/akii-seo-ai-search-optimizer/tree/main/skills/content-translation)**<br>توطين المحتوى العربي لمحركات البحث *(مزامنة من GitHub / Synced)* | [@akii-technologies-ltd](https://github.com/akii-technologies-ltd) | `Media & Localization` | Translate and localize content for international SEO. Use when the user asks to "translate content", "localize my site", "multilingual SEO", "translate to <language>", "international SEO", "hreflang", "multi-language website", "global content strategy", or wants to expand to new markets. | `npx skills add akii-technologies-ltd/akii-seo-ai-search-optimizer --skill content-translation` |
| **[doc-to-word-rtl](https://github.com/arabic-ai-lab/awesome-arabic-claude-skills/tree/main/skills/doc-to-word-rtl)**<br>تحويل مستندات Claude إلى ورد (عربي RTL و APA) *(مدمجة / Native)* | [@arabic-ai-lab](https://github.com/arabic-ai-lab) | `Documents & Academic Writing` | Exports a Claude Doc (claude.ai artifact link) to a Word .docx, Arabic docs in a right-to-left Saudi thesis house style and English docs in APA 7. Use when asked to turn a Claude Doc into Word, docx, ملف وورد or تحويل المستند إلى ورد. Also read for a formal Arabic Word report with a cover page, table of contents and APA references (docx فورمال, غلاف + فهرس). | `npx skills add arabic-ai-lab/awesome-arabic-claude-skills --skill doc-to-word-rtl` |
| **[humanpen](https://github.com/humanpen/humanpen-skill)**<br>HumanPen — أنسنة مستندات DOCX/PPTX وإعادة صياغتها بلغة المستند الأصلية (35 لغة، منها العربية) *(مزامنة من GitHub / Synced)* | [@humanpen](https://github.com/humanpen) | `Documents & Academic Writing` | Humanize document files with HumanPen to lower their AI-detection score. Rewrite a whole .docx/.pptx, or only the passages a Turnitin/iThenticate AI report flagged, while keeping every fact, number, citation, table and formula intact. Also converts citations to one style (APA, MLA, IEEE, GB/T 7714), condenses a document to a word budget, and translates while preserving layout. Use when the user points at a document FILE (.docx/.pptx; translate also takes .pdf/.xlsx/.epub/.html/.txt) or such an AI report and wants any of these; not for text pasted into chat. Also hands a whole research, data analysis or writing task, with its files, to HumanPen's cloud agents (`project` commands). | `npx skills add humanpen/humanpen-skill` |
| **[presentation](https://github.com/karem505/karem-arabic-presentation/tree/master/skills/presentation)**<br>presentation *(مزامنة من GitHub / Synced)* | [@karem505](https://github.com/karem505) | `General` | Convert any content (markdown, text, documents, research) into stunning single-file HTML presentations with full Arabic support, SVG icons, beautiful animations, and motion graphics. Use when creating slideshows, converting documents to presentations, or building visual content. | `npx skills add karem505/karem-arabic-presentation --skill presentation` |
| **[video-caption-mcp](https://github.com/EngDawood/video-caption/tree/main/skills/video-caption-mcp)**<br>video-caption-mcp *(مزامنة من GitHub / Synced)* | [@EngDawood](https://github.com/EngDawood) | `General` | This skill should be used when the user asks to "caption this video", "burn subtitles into this TikTok", "translate this reel", "add Arabic captions to this video", "subtitle this YouTube short", "change the caption font", "fix this caption line", asks how to connect to or use the video-caption MCP server, or mentions its tools by name (submit_job, job_status, get_output, cancel_job, restyle_job, fix_script). Covers connecting to the /mcp endpoint, submitting a caption job, polling it, returning the finished download link, and restyling, correcting or stopping a job. | `npx skills add EngDawood/video-caption --skill video-caption-mcp` |

<!-- SKILLS_TABLE_END -->

---

## أوامر كلود السريعة / Claude Code Slash Commands

تتضمن المهارات أوامر سريعة (Slash Commands) يمكن استدعاؤها مباشرة داخل Claude Code:

<!-- COMMANDS_TABLE_START -->

*لا توجد أوامر مخصصة حالياً.*

<!-- COMMANDS_TABLE_END -->

---

## أدوات ومخدمات MCP عربية / Arabic MCP Servers & Tools

مجموعة من مخدمات بروتوكول سياق النموذج (Model Context Protocol - MCP) والأدوات الداعمة للمحتوى والبيانات العربية:

| الأداة / المخدم | الوصف | الرابط |
| :--- | :--- | :--- |
| **Arabic Scholar MCP** | مخدم MCP للبحث الأكاديمي والتحقيق والوصول للمصادر التراثية والإسلامية | [المستودع](https://github.com/EngDawood/arabic-scholar-mcp-server) |
| **Arabic Video Subtitles Skill** | دليل معايير وقواعد الترجمة المرئية والتفريغ النصي العربي (Netflix TTSG) | [المستودع](https://github.com/arabic-ai-lab/arabic-video-subtitles-skill) |
| **Thmanyah Font Web** | حزمة وتطبيق ويب لخطوط ثمانية ودعم التيبوغرافيا العربية الحديثة | [المستودع](https://github.com/EngDawood/thmanyah-font-web) |

---

## المزامنة التلقائية عبر GitHub Actions / GitHub Actions Automation

يحتوي المستودع على منظومة متكاملة لأتمتة إضافة وتحديث المهارات:
- **فحص الترويسة والصيغة (Validation)**: التحقق من التزام كل ملف `SKILL.md` بمعايير صيغة YAML Frontmatter وعدم تجاوز الوصف لـ 1024 حرفاً ووجود معايير التفعيل.
- **تحديث سجل `skills.json`**: توليد ملف JSON مهيكل يمكن للأدوات الخارجية وواجهات السطر البرمجي (CLI) قراءته برمجياً.
- **تحديث الـ README دورياً**: حقن المهارات المدمجة والخارجية من `sources.json` مباشرة في جدول الفهرس أعلاه.
- **إضافة المهارات عبر الـ Issues والـ PRs**: عند اعتماد مساهمة، يقوم الـ Workflow بمزامنة المحتوى فوراً.

---

## دليل المساهمة / Contributing

نرحب بجميع المساهمات من المجتمع العربي والعالمي!
- لإضافة مهارة جديدة: افتح [Pull Request](CONTRIBUTING.md) أو أرسل اقتراحك عبر [نموذج المهارات](../../issues/new?template=submit_skill.yml).
- للمزيد من التفاصيل، راجع [دليل المساهمة CONTRIBUTING.md](CONTRIBUTING.md).

---

## الترخيص / License

من تطوير **داوود صالح**: [dwdlab.dev](https://dwdlab.dev)، وعلى X: [@dawoodev](https://x.com/dawoodev).

هذا المشروع مرخص تحت رخصة **MIT**. راجع ملف [LICENSE](LICENSE) لمزيد من التفاصيل. الاستخدام والتعديل مسموحان مجاناً. وعند إعادة النشر يجب إبقاء إشعار الحقوق باسم المؤلف، فلا تحذفه ولا تنسب العمل إلى نفسك. ومهارات المؤلفين الآخرين تبقى بتراخيصهم وأسمائهم.