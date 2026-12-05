# Saudi Cybersecurity Ecosystem

An interactive, scroll-driven map of the Saudi cybersecurity ecosystem, shown as four rings around a central core.

**Live demo:** https://daniyahalharb68i.github.io/saudi-cyber-ecosystem/

![Preview](preview.png)

## What it shows

As you scroll, the map reveals the ecosystem one ring at a time:

| Ring | Layer | Examples |
|---|---|---|
| 1 | Regulations, frameworks & policies | NCA, SDAIA, DGA, CST, SAMA |
| 2 | Key players: NCA-licensed Tier 1 providers | SITE, TCC, Cyberani, Sirar, Haboob, SAMI-AEC |
| 3 | Core cybersecurity services & solutions | SOC/MDR, Pen Testing, GRC, DFIR, SIEM/XDR, IAM, Cloud Security, DLP |
| 4 | Sectors that rely on cybersecurity | Government, Finance, Energy, Telecom, Healthcare, Transport, Education, E-commerce |

## Features

- Scroll-driven storytelling: each scroll step reveals one item and shows its full name in the header
- **Bilingual:** switch between English and Arabic (full RTL layout); the choice is remembered
- **Show all / Replay** button to skip the scroll animation
- Tap or click any revealed item to see its full name
- **Regulators' frameworks:** click any regulator in ring 1 to see its frameworks and controls. The NCA view lists all 19 regulatory documents published by the NCA, grouped into controls, frameworks and guidelines. The SDAIA view includes the National AI Risk Management Framework
- **Licensed SOC providers:** click the SOC / MDR node to see every managed SOC provider licensed by the National Cybersecurity Authority (NCA), grouped into Tier 1 (6) and Tier 2 (20)
- Progress bar at the top of the page
- Automatic light and dark mode, and reduced motion when the device asks for it
- Mobile-friendly: on small screens the map hides its tiny labels and the header carries the names
- Accessible: a text version of the whole map is available to screen readers
- No libraries and no build step: plain HTML, CSS and JavaScript

## Project structure

```
index.html   the page (HTML, CSS and JavaScript)
logos/       organization logos
README.md
```

## Run it locally

Download the repository and open `index.html` in any modern browser. Nothing to install.

To edit the content, change the `D` array in `index.html`. Each item has an English name (`en`), an Arabic name (`ar`), and optionally a logo file from `logos/`.

## Built with

- HTML5 and inline SVG
- CSS custom properties (light/dark theming)
- Vanilla JavaScript

## Data source

Licensing tiers come from the [NCA licensing registry](https://nca.gov.sa/en/registration-and-licensing/) (last updated 2026-08-16). To update them, edit the `TIER2` list in `index.html`; Tier 1 is the ring-2 list in `D`.

Regulators' documents are in the `REG` object in `index.html`. The NCA list mirrors the [NCA regulatory documents page](https://nca.gov.sa/ar/regulatory-documents/) (retrieved 2026-11-16); the lists for SDAIA, DGA, CST and SAMA cover key documents only.

## Disclaimer

This is a personal, educational project. The list of organizations is illustrative and not exhaustive.

---

## نبذة بالعربية

**منظومة الأمن السيبراني في المملكة:** خريطة تفاعلية تظهر على شكل أربع دوائر تتكشّف مع التمرير: الجهات التنظيمية، ثم أبرز الشركات الوطنية، ثم الخدمات والحلول الأساسية، ثم القطاعات المستفيدة.
