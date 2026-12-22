# Flávio Conca

Technology director / CTO building e-commerce, security and AI-assisted
engineering products. Most of my production work lives in private company
repositories; the public projects below are where I build in the open,
with tests, changelogs and documented trade-offs.

<div> 
  <a href="https://www.linkedin.com/in/flavio-conca/" target="_blank">
    <img src="https://img.shields.io/badge/-LinkedIn-%230077B5?style=for-the-badge&logo=linkedin&logoColor=white" target="_blank">
  </a> 
</div>

## Companies & products

- **[WITTK](https://wittk.work)** — e-commerce development: apps and themes
  for Shopify, WooCommerce, Loja Integrada and Nuvemshop, including
  "no back-end" Shopify apps for Brazilian and global merchants.
- **[HiConvert](https://hiconvert.com.br)** — ultrafast sites with Astro and Remix, lightweight themes
  and WordPress plugins that solve real client pain points, plus web
  services and recurring traffic management.
- **[SCANNIT](https://scanit.com.br)** — cybersecurity applications,
  network security, monitoring and defense of servers and networks.
- **[AnyTalk](https://anytalk.com.br)** — WordPress chat plugin with visual conversation flows that
  answer in text and WhatsApp-style voice messages. FAQ answers are
  pre-rendered to audio with the Fish Audio API, and the visitor's name is
  spliced in front at runtime, so a prepared answer feels recorded on
  the spot.
- **[Leadomatic](https://www.leadomatic.com.br)** — lead capture, qualification and segmentation for
  marketing campaigns, as a Chrome extension connected to the Apollo API,
  so leads arrive enriched and scored instead of as a raw form table.
- **[RecorreAI](https://recorreaai.com.br)** — platform where a driver
  scans a traffic ticket, AI reads the infraction, scores the chances of
  a successful appeal in first or second instance, and drafts the defense
  from the ticket plus details the client provides.
- **[Generathor](https://generathor.com.br)** — free utilities that run
  locally in the browser with WebAssembly: QR codes, password and barcode
  generators, hashes and MD5, Google Ads copy that feeds Leadomatic, and
  more, with nothing leaving the visitor's machine.

## Public projects

| Project | What it is | Stack |
|---|---|---|
| [ai-ragjus](https://github.com/fraconca/ai-ragjus) | Local-first RAG over legal documents, running on Ollama | Shell, SQLite vectors |
| [ai-ready-context-template-engine](https://github.com/fraconca/ai-ready-context-template-engine) | Workspace scaffolding that makes any repo readable by AI coding agents | Shell |
| [ext-visual-diff-ai-reporter](https://github.com/fraconca/ext-visual-diff-ai-reporter) | Chrome MV3 extension that turns any page into a visual editing canvas and exports the exact before/after diff as Markdown for an AI coding agent | JavaScript |
| [scanit-web-check](https://github.com/scanitsec/webcheck) | Public security posture checker: headers, cookies, TLS, SPF/DMARC | Go |
| [semver-changelog-check](https://github.com/fraconca/semver-changelog-check) | Semantic Versioning and Keep a Changelog validator with next-version suggestion | Go |
| [lousa](https://lousa.space) ([repo](https://github.com/fraconca/lousa-space-opensource)) | Brazilian Portuguese open whiteboard with mind maps, flowcharts and freehand drawing, fork of Drawnix with pt-BR templates, installable PWA and offline use | React, Nx |

## Utils

Small Chrome extensions I publish for the community, each solving one
annoying problem well. All Manifest V3, all local, no telemetry.

| Extension | What it does |
|---|---|
| [ext-whois-check](https://github.com/fraconca/ext-whois-check) | WHOIS/RDAP lookup for the current tab or any domain via right-click, with Registro.br, Verisign and IANA support, privacy (LGPD/GDPR) detection and free-domain alerts |
| [ext-tab-saver](https://github.com/fraconca/ext-tab-saver) | Exports every open tab to a CSV and reopens them later from that file, deduped, in four languages, no cloud sync needed |
| [ext-visual-diff-ai-reporter](https://github.com/fraconca/ext-visual-diff-ai-reporter) | Edit text, typography, colours and spacing on any live page, then export the before/after diff as Markdown or a printable A4 report for an AI coding agent |
| [ext-3d-model-hunter](https://github.com/fraconca/ext-3d-model-hunter) | Detects 3D models (GLB, glTF, OBJ, FBX) loaded by any page and downloads them in one click, textures included, packaged as a zip |
| [ext-auto-page-refresher](https://github.com/fraconca/ext-auto-page-refresher) | Auto-refreshes tabs on custom intervals or presets, keeps timers alive in the background, and stops with a visual and sound alert when a page errors |

## How I work

- Small, reviewable pull requests with tests and a written rationale:
  context, decision, trade-offs.
- Semantic Versioning, Keep a Changelog and ISO 8601 dates everywhere.
  I am writing a book about exactly that.
- Security and performance as product features, not afterthoughts:
  headers, cookie flags, TLS and DNS hygiene on one side; ultrafast,
  lightweight storefronts on the other.
- AI-assisted development with deterministic context (`AGENTS.md`,
  `.ai/`), so agents follow architecture instead of guessing it.

## Stack

**Languages**<br><br>
<img align="center" alt="JavaScript" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/javascript.svg"/>
<img align="center" alt="CSS3" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/css-3.svg"/>
<img align="center" alt="HTML5" height="40" width="40" hspace="10" vspace="6" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/html5/html5-original.svg"/>
<img align="center" alt="Python" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/python.svg"/>
<img align="center" alt="Go" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/go.svg"/>
<img align="center" alt="PHP" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/php.svg"/>

**Frontend & mobile**<br><br>
<img align="center" alt="React" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/react.svg"/>
<img align="center" alt="Next.js" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/nextjs-icon.svg"/>
<img align="center" alt="Astro" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/astro-icon.svg"/>
<img align="center" alt="Remix" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/remix.svg"/>
<img align="center" alt="Tailwind CSS" height="40" width="40" hspace="10" vspace="6" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/tailwindcss/tailwindcss-original.svg"/>
<img align="center" alt="Ionic" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/ionic-icon.svg"/>
<img align="center" alt="Cordova" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/cordova.svg"/>
<img align="center" alt="Expo" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/expo-icon.svg"/>
<img align="center" alt="Handlebars" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/handlebars.svg"/>
<img align="center" alt="p5.js" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/p5js.svg"/>
<img align="center" alt="Sencha" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/sencha.svg"/>
<img align="center" alt="Axios" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/axios.svg"/>
<img align="center" alt="Socket.io" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/socketio.svg"/>

**Backend & APIs**<br><br>
<img align="center" alt="Node.js" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/nodejs-icon.svg"/>
<img align="center" alt="Flask" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/flask.svg"/>
<img align="center" alt="Symfony" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/symfony.svg"/>
<img align="center" alt="Composer" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/composer.svg"/>
<img align="center" alt="JWT" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/jwt-icon.svg"/>
<img align="center" alt="Swagger" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/swagger.svg"/>

**Databases**<br><br>
<img align="center" alt="PostgreSQL" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/postgresql.svg"/>
<img align="center" alt="MySQL" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/mysql.svg"/>
<img align="center" alt="MongoDB" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/mongodb.svg"/>
<img align="center" alt="Redis" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/redis-icon.svg"/>
<img align="center" alt="SQLite" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/sqlite.svg"/>
<img align="center" alt="CouchDB" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/couchdb-icon.svg"/>
<img align="center" alt="Couchbase" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/couchbase.svg"/>
<img align="center" alt="PouchDB" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/pouchdb.svg"/>
<img align="center" alt="Derby" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/derby.svg"/>
<img align="center" alt="Firebase" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/firebase-icon.svg"/>

**Cloud & infrastructure**<br><br>
<img align="center" alt="AWS" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/aws.svg"/>
<img align="center" alt="Linode" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/linode.svg"/>
<img align="center" alt="Fly.io" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/fly-icon.svg"/>
<img align="center" alt="Vercel" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/vercel.svg"/>
<img align="center" alt="Cloudflare" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/cloudflare-icon.svg"/>
<img align="center" alt="Akamai" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/akamai.svg"/>
<img align="center" alt="Docker" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/docker-icon.svg"/>
<img align="center" alt="cPanel" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/cpanel.svg"/>
<img align="center" alt="ngrok" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/ngrok.svg"/>
<img align="center" alt="Datadog" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/datadog-icon.svg"/>
<img align="center" alt="Snyk" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/snyk.svg"/>

**Browser extensions**<br><br>
<img align="center" alt="Chrome Web Store" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/chrome-web-store.svg"/>

**E-commerce & CMS**<br><br>
<img align="center" alt="Shopify" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/shopify.svg"/>
<img align="center" alt="WordPress" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/wordpress-icon.svg"/>
<img align="center" alt="WooCommerce" height="40" width="40" hspace="10" vspace="6" src="https://devicons.io/devicons/icons/woocommerce-icon.svg"/>
<br><br>

## Contact

- LinkedIn: [Flávio Conca](https://www.linkedin.com/in/flavio-conca)
- Companies: [wittk.work](https://wittk.work) · [hiconvert.com.br](https://hiconvert.com.br) · [scanit.com.br](https://scanit.com.br)

Interested in conversations about CTO and Head of Engineering roles where
e-commerce, security and applied AI meet.

