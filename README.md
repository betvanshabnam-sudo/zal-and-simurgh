# Zal and the Simurgh · زال و سیمرغ

An interactive bilingual storybook by **Shabnam Betvan**, inspired by Ferdowsi’s *Shahnameh*, part of the **1001 Nights / هزار و یک شب** collection. A Persian pop-up book comes to life with seven narrated chapters, miniature-inspired illustrations, scroll-driven scenes, page turns and sound.

## Download

| File | Contents |
| --- | --- |
| [PROMPT.pdf](https://github.com/betvanshabnam-sudo/zal-and-simurgh/releases/download/v1.0.0/PROMPT.pdf) | Complete 10-page scenario, visual prompts and narration |
| [source-code.zip](https://github.com/betvanshabnam-sudo/zal-and-simurgh/releases/download/v1.0.0/source-code.zip) | Editable website source, story data, media, build scripts, tests, README and deployment guide |
| [cloudflare-ready.zip](https://github.com/betvanshabnam-sudo/zal-and-simurgh/releases/download/v1.0.0/cloudflare-ready.zip) | Prebuilt static website, ready for Cloudflare Pages Direct Upload |

All files are available in the [v1.0.0 release](https://github.com/betvanshabnam-sudo/zal-and-simurgh/releases/tag/v1.0.0). Download the named **source-code.zip** asset, not GitHub's automatically generated tag archive.

## Run locally

Extract source-code.zip, open its extracted project directory (where package.json lives), then run with Node.js 18 or newer:

```bash
npm ci
npm run build
npm run preview
```

Open http://localhost:8788. No runtime framework, server, database or API keys are required. The existing narrated audio and clips are bundled in src/media; regenerating them is unnecessary.

## Deploy to Cloudflare Pages

1. Download cloudflare-ready.zip.
2. Open **Workers & Pages** in Cloudflare and create a Pages project using **Direct Upload**.
3. Upload the ZIP (or extract and upload its contents). index.html is at the archive root.
4. Deploy and open the project's pages.dev URL.

The validated build has 52 files, 23.6 MiB uncompressed; the largest file is under 5 MiB. No environment variables are required. For Git-based deployment, extract the source into a repository and configure the build command npm run build and output directory dist.

## Features

- Bilingual Persian RTL / English LTR, seven complete narrated chapters
- CSS 3D book opening, scroll-scrubbed films and interactive hotspots
- Reading and cinematic modes, sentence captions and responsive layout
- Searchable 100-story catalogue with local favourites and progress; the other 99 stories are marked in preparation

## راهنمای فارسی

برای دریافت پرامپت روی **PROMPT.pdf**، برای سورس قابل ویرایش روی **source-code.zip** و برای انتشار مستقیم در Cloudflare روی **cloudflare-ready.zip** در جدول بالا کلیک کنید. راهنمای کامل اجرا نیز داخل فایل‌های README.md و DEPLOY.md در سورس قرار دارد.

## Credits and usage

See the original README in the source archive for credits and licensing. Persian synthetic narration is CC BY-NC 4.0 (non-commercial); commercial deployments need a suitably licensed replacement voice. English narration uses Kokoro-82M; Lalezar and Vazirmatn are SIL OFL fonts. Public access does not grant a blanket commercial or open-source licence to every asset.
