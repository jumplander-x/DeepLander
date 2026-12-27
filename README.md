<div align="center">

<a href="https://jumplander.org/fa/home">
  <img src="https://www.jumplander.org/assets/images/logo/logo-jumplander-v2.png" alt="JumpLander" width="260">
</a>

# JumpLander

**Building AI agents & infrastructure.**  
**ساخت ایجنت‌ها و زیرساخت مهندسی هوش مصنوعی.**

[![Official website](https://img.shields.io/badge/Website-JumpLander.org-8BC34A?style=flat-square&labelColor=121416)](https://jumplander.org/fa/home)
[![GitHub](https://img.shields.io/badge/GitHub-Projects-181B1E?style=flat-square&logo=github&logoColor=white)](https://github.com/jumplander-readme)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Models%20%26%20Data-8BC34A?style=flat-square&labelColor=121416)](https://huggingface.co/jumplander)

[Website](https://jumplander.org/fa/home) · [JX](https://jumplander.org/fa/jx) · [JumpPedia](https://jumplander.org/fa/pedia) · [Academy](https://jumplander.org/fa/academy) · [Documentation](https://jumplander.org/fa/docs) · [فارسی](#فارسی)

</div>

---

## About JumpLander

JumpLander is an independent AI engineering project building practical software-development agents, prompt and skill engineering tools, model research infrastructure, and technical learning resources.

Our first agent, **JX**, focuses on software engineering: understanding actual repositories, planning work, reviewing changes and verifying results. The long-term goal is to develop reusable infrastructure for specialized agents, while keeping their individual products, capabilities, and release status distinct.

This repository contains the **standalone JumpLander introduction page**, not the JX runtime or the full production website. The page presents the ecosystem and links to official resources. It does not host model inference, collect API keys, register users or sell AI subscriptions.

## Ecosystem

| Project | Focus | Current status |
| :--- | :--- | :--- |
| **[JX](https://jumplander.org/fa/jx)** | Software engineering agent, repository-aware workflows, changes and verification | Active development; separate local Python runtime is planned. The website is for introduction and demo. |
| **[JumpPedia Tools](https://jumplander.org/fa/pedia)** | Local workspace for prompt engineering, skills and agent design | Local 1.0.0-rc.2 release candidate: 17 tools, personal AvalAI API key, optional local history and bilingual documentation. Public source release follows license selection. |
| **Model Studio** | Research and evaluation workspace for models and datasets | Candidate under development and target-environment testing. See the [roadmap](https://jumplander.org/fa/roadmap). |
| **[JumpPedia](https://jumplander.org/fa/pedia)** | Technical knowledge, prompts, skills and community | Knowledge and educational content; separate from standalone tools. |
| **[Academy](https://jumplander.org/fa/academy)** | AI engineering education and tutorials | Educational resources and learning tracks. |
| **[Models & datasets](https://huggingface.co/jumplander)** | Programming, agent workflows and model research | Discover published artifacts and their individual documentation and licenses. |

> Product capabilities are described according to their verified or planned status. A UI demo, a release candidate, and a production-ready runtime are not interchangeable.

## Development principles

### Local-first tools and source releases

- Build independently runnable applications; the official website serves as their entry point, introduction and demo.
- Where a tool requires model inference, let the user connect their own API key (BYOK). Provider usage and charges are separate from JumpLander; local interfaces do not imply offline inference.
- Design JX around controlled tool access, local projects, persistent conversation state, reviewable changes and measurable outcomes. These are engineering goals for the planned local runtime, not claims that the current web demo already provides native terminal and browser access.
- Release individual projects after testing and selection of a suitable public code license. Do not equate public source visibility with an open-source license.

### Knowledge and specialist services

JumpPedia knowledge, educational material, prompts and skills remain distinct from the standalone application runtime. Premium specialist content and future bespoke organizational-agent development are separate value and revenue paths; they do not require turning local tools into a hosted subscription platform.

### Research directions

- Repository understanding, controlled tool use, patch review and software verification.
- Persistent memory, context selection, measured token consumption and cost per successful task.
- Model development, structured datasets, lightweight model experiments and evaluation.
- Persian and English technical resources, prompt contracts and reusable Agent Skills.

## Landing page design

The current index.html uses JumpLander's black background, neutral charcoal cards, green #8BC34A accents, rounded surfaces and a developer-focused visual language. The hero visual presents the complete JumpLander ecosystem: JX, JumpPedia, Model Studio, Academy and research infrastructure. It is an informational ecosystem map, not an interactive simulator or claim of live model performance.

| Technology | Purpose |
| :--- | :--- |
| HTML5 | Semantic, accessible page structure |
| Inline CSS | Responsive dark design without a CDN or build step |
| Native JavaScript | Mobile navigation only |
| Inline SVG | Lightweight interface icons |
| Vazirmatn | Embedded Persian typography under its SIL Open Font License |
| WebP | Embedded brand logo |
| Schema.org JSON-LD | Organization metadata |
  
The page is self-contained: the font and logo are embedded; the ecosystem map is built with HTML/CSS and inline icons. It does not need PHP, a database, Tailwind CDN or Node.js.

## Project structure

```text
/
├── index.html       # Standalone JumpLander introduction page
├── README.md        # This repository's documentation
└── CNAME            # Optional; keep existing custom-domain configuration if present
```

The two files do not replace the live PHP website or the individual software repositories. If this repository already uses GitHub Pages or a custom domain, keep its existing configuration.

## Quick start

Download the current repository using GitHub's Code menu or clone the URL shown there. Open index.html in a browser. Alternatively, serve the repository locally for testing:

```bash
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000). No API key, dependency install or authentication is required for this static page.

## Official links

- Website: [jumplander.org](https://jumplander.org/)
- JX introduction: [jumplander.org/fa/jx](https://jumplander.org/fa/jx)
- JumpPedia: [jumplander.org/fa/pedia](https://jumplander.org/fa/pedia)
- Academy: [jumplander.org/fa/academy](https://jumplander.org/fa/academy)
- Documentation: [jumplander.org/fa/docs](https://jumplander.org/fa/docs)
- Articles: [jumplander.org/fa/blogs](https://jumplander.org/fa/blogs)
- Roadmap: [jumplander.org/fa/roadmap](https://jumplander.org/fa/roadmap)
- GitHub: [jumplander-readme](https://github.com/jumplander-readme)
- Hugging Face: [jumplander](https://huggingface.co/jumplander)
- Contact: [jumplander.org/fa/contact](https://jumplander.org/fa/contact)

Dedicated product repository links should be added only once their public URLs are confirmed.

## Contributing

Technical suggestions, documentation corrections, Persian/English improvements, accessibility reviews and reproducible bug reports are welcome through the relevant repository. For a report, include the project version, environment, steps to reproduce and the observed result. Do not include personal API keys, workspace databases, user data or proprietary assets in a contribution.

**Maintainer:** Os Odyssey — Founder / Developer of JumpLander · [GitHub](https://github.com/osodyssey)

## License

This README does not grant a public software license. Refer to the repository's existing LICENSE file for the applicable terms; individual code, datasets, models and documentation may have different licenses. The embedded Vazirmatn font in the landing page is separately covered by its included SIL Open Font License. JumpLander names and visual assets remain distinct brand assets. Always review the exact license of a specific downloadable product before reuse or redistribution.

---

## فارسی

<div dir="rtl">

### درباره جامپ‌لندر

جامپ‌لندر پروژه مستقلی در حوزه مهندسی هوش مصنوعی است که روی ساخت ایجنت‌های هوش مصنوعی، ابزارهای مستقل توسعه نرم‌افزار، مهندسی پرامپت و مهارت، استودیوی پژوهش مدل و منابع آموزشی تمرکز دارد.

**JX** اولین ایجنت تخصصی جامپ‌لندر برای توسعه نرم‌افزار است. هدف، ایجاد یک هسته قابل توسعه برای درک پروژه، برنامه‌ریزی، تغییرات قابل بازبینی و تأیید نتیجه است؛ نه یک چت‌بات همه‌کاره. این مخزن فقط سورس صفحه معرفی مستقل جامپ‌لندر را شامل می‌شود، نه موتور اجرایی JX یا سورس کامل وب‌سایت اصلی.

### محصولات و وضعیت فعلی

| پروژه | کاربرد | وضعیت |
| :--- | :--- | :--- |
| **[JX](https://jumplander.org/fa/jx)** | ایجنت تخصصی مهندسی نرم‌افزار | در حال توسعه؛ هسته مستقل Python و اجرای محلی در برنامه توسعه قرار دارند. |
| **[JumpPedia Tools](https://jumplander.org/fa/pedia)** | مهندسی پرامپت، مهارت و طراحی ایجنت | نسخه محلی کاندید انتشار 1.0.0-rc.2 با ۱۷ ابزار و اتصال AvalAI؛ انتشار عمومی پس از تعیین مجوز. |
| **Model Studio** | پژوهش، آزمایش و آموزش مدل | کاندید توسعه و تست روی زیرساخت‌های مقصد؛ [مسیر توسعه](https://jumplander.org/fa/roadmap). |
| **[JumpPedia](https://jumplander.org/fa/pedia)** | دانشنامه، پرامپت، مهارت و مشارکت تخصصی | بخش دانش و منابع فنی مستقل از ابزار دانلودی. |
| **[Academy](https://jumplander.org/fa/academy)** | آموزش مهندسی هوش مصنوعی | مطالب و آموزش‌های کاربردی. |
| **[Hugging Face](https://huggingface.co/jumplander)** | دیتاست و مدل‌های پژوهشی | منابع منتشرشده با مستندات و مجوز جداگانه. |

### سیاست فعلی

- انتشار ابزارهای مستقل برای اجرای محلی، پس از تکمیل تست و تعیین مجوز هر مخزن؛ وب‌سایت صرفاً معرفی و دمو.
- استفاده از کلید API شخصی کاربر (BYOK) برای مدل‌های آنلاین. هزینه مدل مستقیماً متعلق به حساب کاربر نزد ارائه‌دهنده است.
- تمرکز JX روی توسعه نرم‌افزار؛ مدیریت دسترسی، حافظه پروژه، مصرف توکن و آزمون واقعی جزو اهداف مهندسی نسخه Local هستند.
- منابع آموزشی جامپ‌پدیا و آکادمی در کنار محتوای ممتاز مانند مهارت و پرامپت؛ خدمات طراحی ایجنت تخصصی سازمانی مسیر توسعه آینده است.
- اعلام دقیق وضعیت: تحقیق، پیش‌نمایش، نسخه کاندید یا نسخه منتشرشده. هیچ لینک دانلود یا قابلیت اجرایی تأییدنشده به‌عنوان قابلیت آماده معرفی نمی‌شود.

### طراحی و اجرا

صفحه معرفی هماهنگ با زبان بصری فعلی جامپ‌لندر است: پس‌زمینه سیاه، کادرهای طوسی خنثی، رنگ سبز برند، تایپوگرافی فارسی، ناوبری واکنش‌گرا و نقشه معرفی کامل اکوسیستم جامپ‌لندر. همه استایل‌ها و دارایی‌های نمایشی داخل همان index.html قرار دارند تا برای مشاهده به نصب وابستگی نیاز نباشد.

فایل index.html را در مرورگر باز کنید یا با فرمان python -m http.server 8000 از پوشه مخزن اجرا کنید. فایل README.md مستندات مخزن است. اگر مخزن از GitHub Pages یا دامنه اختصاصی استفاده می‌کند، تنظیمات و فایل CNAME فعلی آن را حفظ کنید.

### مشارکت و مجوز

پیشنهاد فنی، اصلاح UI و دسترس‌پذیری، مستندات و گزارش خطا با مراحل بازتولید ارزشمند است. کلید API و داده محلی یا شخصی را در مخزن قرار ندهید. شرایط استفاده و بازنشر هر پروژه طبق فایل LICENSE همان مخزن مشخص می‌شود؛ نشان تجاری و فونت همراه، مجوزهای مستقل دارند.

**توسعه‌دهنده:** Os Odyssey · [GitHub](https://github.com/osodyssey)

</div>

---

<div align="center">
  <strong>JumpLander — Building AI agents &amp; infrastructure.</strong><br>
  <a href="https://jumplander.org/">Official website</a> · <a href="https://github.com/jumplander-readme">GitHub</a> · <a href="https://huggingface.co/jumplander">Hugging Face</a>
</div>
