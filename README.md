# Any1Tan

Local-first **developer guardrails**, **offline finance & healthcare EDI parsers**, and **privacy-first Mac apps**.

Every open-source repo below is MIT-licensed, runs strictly locally with zero telemetry, and ships prebuilt releases you can verify right away. Pro desktop and web companions unlock batch workflows, OCR, and formatted deliverables.

---

## Live Model Context Protocol (MCP) Servers

Connect Claude Desktop, Cursor, Windsurf, or Cline directly to our zero-install Streamable HTTP or offline local `stdio` MCP servers:

- **[any1tan/mcp-servers](https://github.com/any1tan/mcp-servers)** · **[mcp.any1tan.com](https://mcp.any1tan.com/)** ([`/.well-known/mcp.json`](https://mcp.any1tan.com/.well-known/mcp.json)) — 7 live Streamable HTTP MCP endpoints + 1-click client configs.
- **[GEO & AI-Search Visibility Auditor MCP + MV3](https://github.com/any1tan/geo-ai-visibility-auditor)** — Zero-dependency 100-point ChatGPT/Perplexity/Claude citation readiness auditor (`robots.txt` AI bots, `/llms.txt` validator & generator, `Offer`/`FAQPage` JSON-LD, BLUF fact tables) via `npx -y github:any1tan/geo-ai-visibility-auditor` and Chrome/Firefox MV3 extension.
- **[ERA 835 Stateless MCP Server](https://github.com/any1tan/era835-mcp-server)** & **[ERA835 Denial Decoder](https://github.com/any1tan/era835-denial-decoder)** (`https://api.any1tan.com/mcp/era835` + offline `stdio`) — Zero-PHI `X12 835` remittance denial parser (`BPR`/`CLP`/`CAS`), exact integer-cent claim balancer, and `CARC`/`RARC` lookup ([era835viewer.com](https://era835viewer.com/) · [X12 277CA Viewer](https://era835viewer.com/x12-277ca-claim-acknowledgment-viewer) · [277CA STC Reference](https://gist.github.com/any1tan/a9c3aaa1b0acddcfb302768ceab99172) · [CMS-1500 Modifier & POS Checker](https://era835viewer.com/cms-1500-modifier-pos-checker) · [CMS-1500 Box 24D & POS 10/02 Guide](https://gist.github.com/any1tan/adc900af5d24af5acb4eef839ab3ddbc) · [X12 271 Eligibility & Jan Deductible Estimator](https://era835viewer.com/x12-271-eligibility-benefit-viewer-and-patient-cost-estimator) · [X12 271 EB & Deductible Math](https://gist.github.com/any1tan/12e8e5d872c54ba05c8ca0c287c82703)).
- **[MT940 & ISO 20022 camt.053 MCP Server](https://github.com/any1tan/mt940-camt053-mcp-server)** (offline `stdio` + CLI) — Zero-dependency SWIFT `MT940`/`MT942` & `camt.053` statement parser, BigInt penny-exact balance auditor, IBAN masker, and CSV/Web Connect `.QBO` converter ([mt940viewer.com](https://mt940viewer.com/) · [OFX/QFX/QBO Viewer to CSV](https://mt940viewer.com/ofx-qfx-qbo-viewer-to-csv/) · [OFX/FITID Tie-Out Guide](https://gist.github.com/any1tan/baf3c7cd9820dc8991e6f8f72e9bb757) · [NACHA ACH File Viewer & Validator](https://mt940viewer.com/nacha-ach-file-viewer-and-validator/) · [NACHA 94-Byte & ABA Math](https://gist.github.com/any1tan/cb8ac5a1d9728e97e884bcf65b88af85) · [camt.054 & camt.052 Viewer](https://mt940viewer.com/camt-054-camt-052-xml-viewer/) · [camt.053 to MT940](https://mt940viewer.com/camt-053-to-mt940-converter/) · [CSV to QBO](https://mt940viewer.com/csv-to-qbo-converter/) · [QR/SEPA Batch Math](https://gist.github.com/any1tan/787e601572be4af6be388b4a24b773ba) · [LedgerLocal on Mac App Store](https://apps.apple.com/us/app/ledgerlocal-bank-statements/id6841832311?mt=12)).
- **[SPSS .SAV & Stata .DTA Codebook MCP Server](https://github.com/any1tan/sav-dta-mcp-server)** (offline `stdio` + CLI) — Zero-dependency binary `.sav` (`$FL2`) & `.dta` (`114`–`118`) codebook inspector, IRB-redacted row previewer, and multi-wave schema diff ([StatTableDesk on Mac App Store](https://apps.apple.com/us/app/stattabledesk/id6841832475?mt=12)).

## Developer & AI Engineering Guardrails

| Repository | What It Does (Free, MIT) | Install | Companion / Pro |
| --- | --- | --- | --- |
| [pg-migration-lock-guard](https://github.com/any1tan/pg-migration-lock-guard) | Flags PostgreSQL table locks, rewrites, missing timeouts & `CONCURRENTLY` transaction hazards (Prisma, Drizzle, Flyway, Alembic) | [Open VSX](https://open-vsx.org/extension/any1tan/pg-migration-lock-guard) · [Releases](https://github.com/any1tan/pg-migration-lock-guard/releases/latest) · CLI | **Team CI Gate (`$39`)** ([CI Pack](https://codextheme.tools/tools/postgres-migration-lock-checker/#ci-pack) · [Pricing](https://codextheme.tools/pricing)) |
| [agent-skill-mcp-linter](https://github.com/any1tan/agent-skill-mcp-linter) | Lints `SKILL.md`, `AGENTS.md`, `CLAUDE.md`, `.cursorrules` & `mcp.json` for secrets, broken links, schema errors & token budgets | [Open VSX](https://open-vsx.org/extension/any1tan/agent-skill-mcp-linter) · [Releases](https://github.com/any1tan/agent-skill-mcp-linter/releases/latest) · CLI | [Skill Validator](https://codextheme.tools/tools/skill-md-validator/) · [Pricing](https://codextheme.tools/pricing) |
| [survey-codebook-diff](https://github.com/any1tan/survey-codebook-diff) | Compares SPSS `.sav`/`.zsav` & Stata `.dta` codebooks locally to catch missing-code & value-label drift before merges | [Open VSX](https://open-vsx.org/extension/any1tan/survey-codebook-diff) · [Releases](https://github.com/any1tan/survey-codebook-diff/releases/latest) | **StatTableDesk** ([Mac](https://scrollytellinggenerator.com/mac) · [App Store](https://apps.apple.com/us/app/stattabledesk-sav-dta/id6841832475?mt=12)) |

## Offline Finance & Healthcare EDI Parsers

| Repository | What It Does (Free, MIT) | Install | Companion / Pro |
| --- | --- | --- | --- |
| [era835-denial-decoder](https://github.com/any1tan/era835-denial-decoder) | Offline X12 835 CARC/RARC denial code lookup & integer-cent claim balance checker (Chrome/Edge MV3 + CLI) | [Releases](https://github.com/any1tan/era835-denial-decoder/releases/latest) · CLI | **ERA835Desk (`$49.99`)** ([Mac](https://era835viewer.com/mac/) · [App Store](https://apps.apple.com/us/app/era835desk-remittance-review/id6841830911?mt=12)) · [Web](https://era835viewer.com/) |
| [ledger-paste-qbo](https://github.com/any1tan/ledger-paste-qbo) | Offline CSV/TSV bank statement reconciler with duplicate/gap checks & CSV/IIF/QBO export (Chrome/Edge MV3 + CLI) | [Releases](https://github.com/any1tan/ledger-paste-qbo/releases/latest) · CLI | **LedgerLocal (`$39.99`)** ([Mac](https://bankstatementextractor.com/mac) · [App Store](https://apps.apple.com/us/app/ledgerlocal-bank-statements/id6841832311?mt=12)) · [PDF OCR Web](https://bankstatementextractor.com/) |
| [folio-reconcile-preview](https://github.com/any1tan/folio-reconcile-preview) | Offline BAI2, MT940, ACH/NACHA & X12 835 control checker for Google Sheets & Excel | [Releases](https://github.com/any1tan/folio-reconcile-preview/releases/latest) | **LedgerLocal** & **ERA835Desk** |

## Local-First Image Privacy Tools

| Repository | What It Does (Free, MIT) | Install | Companion / Pro |
| --- | --- | --- | --- |
| [puremeta-stripper](https://github.com/any1tan/puremeta-stripper) | Losslessly inspects & strips PNG/JPEG/WebP EXIF, GPS, AI prompts & provenance containers (Chrome/Edge MV3 + CLI) | [Releases](https://github.com/any1tan/puremeta-stripper/releases/latest) · CLI | **PureMeta (`$19.99`)** ([App Store](https://apps.apple.com/us/app/puremeta-photo-metadata/id6841833319?mt=12)) · **Photo Privacy Desk (`$14.99`)** ([App Store](https://apps.apple.com/us/app/photo-privacy-desk/id6841835917?mt=12)) |
| [puremeta-vault-guard](https://github.com/any1tan/puremeta-vault-guard) | Obsidian plugin to clean image attachments and lint Markdown agent rules/skills locally | [Releases](https://github.com/any1tan/puremeta-vault-guard/releases/latest) | [PureMeta for Mac](https://makehalftone.com/mac/) |


## Native macOS Utilities on the US Mac App Store

| App | Workflow | Access |
| --- | --- | --- |
| **ResetBar** | Track rolling 5-hour & daily AI quota resets (Gemini, Claude, Codex) in your macOS menu bar | [US Mac App Store](https://apps.apple.com/us/app/resetbar/id6841837445?mt=12) · [Direct DMG (`$9.99` Pro)](https://gemini-resets.org/mac) |
| **MeshPartDesk** | Offline multi-part `.3MF` & `.STL` 3D print plate inspector and manifold checker | [US Mac App Store](https://apps.apple.com/us/app/meshpartdesk-3mf-inspector/id6841834454?mt=12) · [Direct DMG (`$14.99` Pro)](https://cookiecutterstlgenerator.com/mac/) · [Depth Map to STL](https://cookiecutterstlgenerator.com/depth-map-to-stl-relief-generator/) · [16-Bit STL Math](https://gist.github.com/any1tan/4dacb2627bfac3f777ef0c97587aeaf7) |
| **Subtitle Offset Desk** | Shift `.SRT` & `.WebVTT` subtitle timestamps by exact ms/frame offsets offline | [US Mac App Store](https://apps.apple.com/us/app/subtitle-offset-desk/id6841835015?mt=12) · [Direct DMG (`$14.99` Pro)](https://headphonedelaytest.com/mac) |
| **StitchJobDesk** | Offline `.DST` & `.PES` embroidery stitch counter, trim analyzer & shop quote estimator | [US Mac App Store](https://apps.apple.com/us/app/stitch-job-desk/id6841832456?mt=12) · [Direct DMG (`$24.99` Pro)](https://embroiderypricingcalculator.com/mac/) |


## Browser Extensions (Chrome Web Store & Firefox Add-ons)

| Extension | What It Does | Store / Direct |
| --- | --- | --- |
| **XReplyGen** (`5.0★`) | Draft replies, posts, threads & quote captions for X with your own point, custom voices & manual posting | [Chrome Web Store](https://chromewebstore.google.com/detail/gmkeohigegkmmjfpgdpabbpkngajojci) · [Web & Pro](https://xreplygen.any1tan.com/) |
| **Portal Invoice Packager** | Package Stripe Billing Portal invoices into one clean ZIP archive & accounting CSV locally in your browser | [Chrome Web Store](https://chromewebstore.google.com/detail/npmkhhfgnlohbcfcclopcafilpjeijnl) · [Firefox AMO](https://addons.mozilla.org/en-US/firefox/user/20075944/) |
| **CodexTheme Palette Bridge** | Sample live page colors locally, tune 4 theme roles & check WCAG contrast before exporting to CodexTheme Builder | [Chrome Web Store](https://chromewebstore.google.com/detail/pgfckgjoieclhkojfdpnlgiogcolkmma) · [Firefox AMO](https://addons.mozilla.org/en-US/firefox/user/20075944/) |
| **GEO & AI-Search Visibility Auditor** | Deterministic 0–100 AI search citation audit (`robots.txt` AI bots, `/llms.txt`, `Offer`/`FAQPage` JSON-LD) | [GitHub](https://github.com/any1tan/geo-ai-visibility-auditor) · [Firefox AMO](https://addons.mozilla.org/en-US/firefox/user/20075944/) |
| **BinanceReplyGen** | Intent-driven Binance Square reply drafts with manual posting & custom voices | [Firefox AMO](https://addons.mozilla.org/en-US/firefox/addon/binancereplygen/) · [Web](https://binancereplygen.any1tan.com/) |
| **BPM Checker & Camelot Key Studio Pro** | Detect live browser audio BPM, Camelot harmonic key wheel & beat-grid drift locally in Chrome & Firefox MV3 (`$19` Pro bundle) | [Ko-fi Pro (`$19`)](https://ko-fi.com/s/b8e4d4624b) · [Pricing & Companion](https://chordfinderfromaudio.com/pricing) · [Firefox AMO](https://addons.mozilla.org/en-US/firefox/user/20075944/) |
| **Privacy Posture & WebRTC Hygiene Auditor Pro** | Audit browser WebRTC ICE exposure, DNS/timezone consistency, canvas/font fingerprint entropy & permission hygiene locally in Chrome & Firefox MV3 (`$19` Pro bundle) | [Ko-fi Pro (`$19`)](https://ko-fi.com/s/a4067f2a89) |

## Browser-Local Creative & Utility Tools

| Tool | What It Does (Free, Browser-Local) | Live Tool & Technical Reference |
| --- | --- | --- |
| **Gemini Artist Styles Prompt Builder** | Compose Gemini Nano Banana 3 `@ArtistStyle` prompts locally with official presets, 4-stop `#HEX` palette locking, quoted typography & 2400×1350 Style Card PNG / Storyboard JSON export | [BulinVideo Prompt Builder](https://bulinvideo.com/gemini-artist-styles-prompt-builder/) · [Nano Banana 3 @ArtistStyle Guide](https://gist.github.com/any1tan/46423f54afe1aadbab20d0b6b3a6541a) |
| **Phase Portrait Plotter & Nullcline Solver** | Plot 2D autonomous ODE phase portraits, marching-squares `dx/dt = 0` & `dy/dt = 0` nullclines, damped Newton equilibria, `O(h⁴)` Jacobian eigenvalues & RK4 orbits locally | [Phase Portrait Plotter](https://phaseportraitplotter.com/) · [Nullclines & Equilibrium Solver](https://phaseportraitplotter.com/nullclines-and-equilibrium-calculator/) · [2×2 Jacobian & RK4 Guide](https://gist.github.com/any1tan/fe80905b3abc4749ad7b04c18399a0d6) |
| **PDF Dark Mode Converter (OLED & E-Ink)** | Convert white-background study PDFs to AMOLED Black, Slate Night, Warm Sepia & 300 DPI Kindle E-Ink presets locally with Smart HSL, Photo Guard & margin auto-trim | [Kindle & iPad Dark PDF Guide](https://pdfdarkmodeconverter.com/dark-mode-pdf-for-kindle-ipad/) · [Offline Batch Pack](https://pdfdarkmodeconverter.com/pricing/) · [OLED & E-Ink Inversion Math](https://gist.github.com/any1tan/3b3e75574408cf4821c020609601a386) |
| **Remove Black Background from PDF Slides** | Strip black, charcoal & navy backgrounds from lecture and pitch-deck PDFs into Crisp Laser White, Warm Paper Handout & 2-Up Notes Grid locally with 16×16 Photo Guard & ISO/IEC 19752 toner-savings math | [Slides to White Converter](https://pdfdarkmodeconverter.com/remove-black-background-from-pdf-slides/) · [Offline Batch Pack](https://pdfdarkmodeconverter.com/pricing/) · [ISO 19752 Toner & 16×16 Photo Guard Guide](https://gist.github.com/any1tan/d3be1f4d4320a4da4f4489d798b80599) |
| **Snow Removal Pricing Calculator** | Price commercial parking lots, 25-home driveway routes, walkway shoveling, rock salt vs calcium chloride 50-lb bags & 12/18/26-storm seasonal contracts locally with 22-push cap math, CSV & 2400×1350 PNG bid cards | [Snow Removal Pricing Calculator](https://lawnmowingcalculator.com/snow-removal-pricing-calculator/) · [Lawn & Snow Credit Packs](https://lawnmowingcalculator.com/pricing/#lawn-credit-packs) · [Per-Push vs. Seasonal Contract Pricing Math](https://gist.github.com/any1tan/454001d89ac4de55f106bfbe0b588a41) |
| **Screen Printing vs. Embroidery Price Calculator** | Compare direct embroidery stitch time & digitizing setup, 1–6 color plastisol screen printing with dark-blank flash cure & DTF gang-sheet transfers across 12–288 garment tiers locally with exact crossover quantities, CSV matrix & 2400×1350 PNG quote cards | [Screen Printing vs. Embroidery Price Calculator](https://embroiderypricingcalculator.com/screen-printing-vs-embroidery-price-calculator/) · [Shop Worksheet Packs](https://embroiderypricingcalculator.com/pricing/) · [StitchJobDesk macOS](https://embroiderypricingcalculator.com/mac/) · [Break-Even Crossover Math](https://gist.github.com/any1tan/b473f6642ee48d412d8b6b54dcef1e42) |
| **Roblox DevEx & Gamepass Revenue Calculator** | Model Roblox Gamepass & Developer Product revenue after integer-floor 30% Marketplace or 40% affiliate splits, convert Earned Robux at the official `$0.0038/R$` (`$380/100k R$`) vs legacy `$0.0035/R$` rate, track the `30,000 R$` DevEx floor & `0%`-fee Engagement-Based Payouts, and export idempotent Luau `ProcessReceipt` code, RFC-4180 CSV & 2400×1350 PNG blueprints | [Roblox DevEx & Gamepass Revenue Calculator](https://gamefromprompt.com/roblox-devex-and-gamepass-revenue-calculator) · [Studio .rbxlx Packs](https://gamefromprompt.com/pricing) · [DevEx $0.0038/R$ & Luau Receipt Math](https://gist.github.com/any1tan/28d8abae4ac7b61b2a9afc2488aa3c40) |
| **STL Wall Thickness & Non-Manifold Repair Checker** | Inspect binary & ASCII `.STL` meshes locally for open boundary edges, non-manifold T-junctions, flipped normals, Euler characteristic (`V - E + F = 2 - 2g`), signed-tetrahedron volume (PLA/PETG/Resin) & `0.2`/`0.4`/`0.6 mm` nozzle wall clearance with 1-click watertight `.STL` repair | [STL Wall Thickness & Non-Manifold Checker](https://cookiecutterstlgenerator.com/stl-wall-thickness-and-non-manifold-checker/) · [Bakery Shop 80-Cutter Pack](https://cookiecutterstlgenerator.com/pricing?pack=shop) · [MeshPartDesk macOS](https://cookiecutterstlgenerator.com/mac/) · [STL Topology & Nozzle Math](https://gist.github.com/any1tan/9b9836a00c52f9f17a5161378ddcac35) |

---

- Website: [any1tan.com](https://any1tan.com/)
- Open VSX Publisher: [open-vsx.org/namespace/any1tan](https://open-vsx.org/extension/any1tan/pg-migration-lock-guard)
