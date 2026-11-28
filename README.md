# Hybrid Study

**A study companion that keeps working when the internet doesn't, and only spends your data when it's worth it.**

Open a lecture PDF and get summaries, questions answered, quizzes, timed exams and diagrams from AI that **runs on your laptop when it can and in the cloud when it must**. Before every request, a router weighs the connection, how hard the task is and how fast your laptop is, then sends it to Gemini Nano in Chrome or to Gemini in the cloud through [Firebase AI Logic](https://firebase.google.com/docs/ai-logic/hybrid-on-device-inference), and tells you where it ran, how long it took and how much data it used.

**Try it:** https://fir-ai-hackathon-9162d.web.app (desktop Chrome 148 or newer for on-device AI; other browsers use the cloud). No PDF to hand? Press **Try a sample lecture**: five pages on moments and equilibrium, written for the app, with formulas, a beam diagram, worked examples and practice questions.

![The Hybrid Study library: open your lecture notes, kept on this laptop](docs/screenshots/library.png)

Built for the [#BuildHybridAI 2026 hackathon](https://firebasehybridaihackathon.devpost.com/). Progress, problems and decisions, day by day: [BUILD_LOG.md](BUILD_LOG.md).

## Why

AI study tools assume fast, cheap, always-on internet. Many students, including in Nigeria where this was built, don't have that:

- **Data is expensive,** so every cloud AI question costs money.
- **Connections drop.** Power cuts, a router that dies, a data bundle that runs out, and the AI tool dies mid-study.
- **On-device AI alone is free and works offline,** but the small model struggles with hard questions, long exams and diagrams.

Students end up choosing between reliable but expensive, and free but weak. Hybrid Study does both, deciding per request.

## How it decides where to run

Every request goes through one router (`src/ai/router.ts`). It looks at:

- **The connection:** offline, slow or solid, from `navigator.onLine` and `navigator.connection` (type, speed, latency, data saver). Because "online" only means connected to *a* network, a cloud request that fails to reach Google marks the internet as down until a quiet check every 15 seconds gets through.
- **How hard the task is:** page summaries and page quizzes are simple. Questions are judged from their wording: cross-page ("across all the chapters"), multi-step ("explain why", "calculate", "compare"), asking for a diagram, or long. Writing and marking exams are hard.
- **How fast this laptop is:** a one-off speed check through Firebase AI Logic when the app first opens.
- **The student's choice:** *Run AI on* Auto, This laptop (the data saver) or Cloud.

Then, in order:

1. The student chose *This laptop* or *Cloud* → that. (Cloud while offline waits in the queue.)
2. No on-device model on this machine → the cloud. Offline → the queue.
3. Offline, or connected but no internet → this laptop. A hard question waits in the offline queue and goes to the cloud by itself when the internet is back.
4. The browser's data saver is on → this laptop.
5. Hard task and a good connection → the cloud.
6. Simple task and a fast enough laptop → this laptop.
7. Otherwise → the cloud if the connection is usable, this laptop if not.

Each decision carries a short reason ("hard question + good connection", "offline"), listed under *How it decides*. Before you press a button, the sheet says where the request will run and roughly what it will cost; afterwards, the answer's badge says what happened, for example **This laptop · 6.1 s · no data used** or **Cloud · 2.4 s · ~6 KB used**. A counter in the top bar adds up the data saved by answering on the laptop.

## Architecture

```mermaid
flowchart TB
  subgraph Laptop["Student's laptop · Chrome"]
    direction TB
    UI["Reader · study sheet · exam mode<br/>(React)"]
    Signals["Connection · internet reachable · task difficulty<br/>laptop speed · data saver · Run AI on"]
    Router{{"Router<br/>src/ai/router.ts"}}
    Queue[("Offline queue<br/>sent when the internet is back")]
    Client["Firebase AI Logic SDK · src/ai/client.ts<br/>one model pinned ONLY_ON_DEVICE, one ONLY_IN_CLOUD,<br/>per output format: text, quiz, written questions, marking"]
    Nano["Gemini Nano<br/>Chrome Prompt API"]
    Store[("IndexedDB<br/>PDFs, notes, highlights, answers, quizzes, exams")]
    Shell["Service worker<br/>app shell, fonts, PDF engine, formula fonts"]
  end
  subgraph Google["Firebase / Google Cloud"]
    AppCheck["App Check<br/>reCAPTCHA Enterprise"]
    Gemini["Gemini<br/>Gemini Developer API"]
    Hosting["Firebase Hosting"]
  end
  UI --> Router
  Signals --> Router
  Router -->|hard task while offline| Queue
  Queue -->|internet back| Router
  Router -->|explicit mode for this request| Client
  Client -->|on device| Nano
  Client -->|in cloud| AppCheck
  AppCheck --> Gemini
  UI --- Store
  Hosting -.->|first visit| Shell
```

## How Firebase AI Logic is used

- **Hybrid inference with the mode chosen per request.** `src/ai/client.ts` creates Firebase AI Logic models with the Gemini Developer API backend, each pinned to `InferenceMode.ONLY_ON_DEVICE` (Gemini Nano through Chrome's Prompt API) or `InferenceMode.ONLY_IN_CLOUD`. The router picks one for every request, so the app always knows, and shows, where an answer ran; `response.inferenceSource` confirms it.
- **One model pair per output format.** Configuration is fixed per model instance, so there is a pair for plain text, quizzes, written exam questions and marking. The structured formats pass one `Schema` as `onDeviceParams.promptOptions.responseConstraint` on-device and as `inCloudParams.generationConfig.responseSchema` in the cloud. Every reply is still parsed and validated (`src/ai/quiz.ts`, `src/ai/examFormat.ts`), and an unusable one is asked for again.
- **Streaming for timing, answers shown whole.** Requests use `generateContentStream`, which gives time-to-first-token; the answer appears whole when it is ready, with a calm waiting state that says where it is running and for how long.
- **Ready before the first question.** The on-device model is loaded into memory when the app opens, and a one-off speed check (a real request through Firebase AI Logic) tells the router whether this laptop is quick enough for everyday tasks.
- **Fails over, never just fails.** A cloud request that can't reach Google (no data, a router with no internet) is re-routed: the laptop answers if it can, otherwise the request is queued. A real refusal, such as an App Check rejection, is shown as an error instead.
- **App Check protects every cloud call:** reCAPTCHA Enterprise on the hosted site, the debug provider in development.

## Features

**Reading**
- **PDF reader** with selectable text on the page, a folding page list, and one bar under the page for turning pages, zoom (75% to 250%) and enlarging the page to fill the screen. Pages are drawn at extra density so small print and formulas stay sharp.
- **Clean text for the AI.** Running headers, footers and page numbers are removed, paragraphs, headings and lists are rebuilt, and symbols that PDFs store in old encodings (which show as empty boxes) are repaired.
- **Highlight, note, ask.** Mark words on the page in three highlighter colours, add notes to a highlight or the page, or ask about the words straight from the page.

**Studying with AI**, on a ruled sheet beside the page, with Summary, Ask, Quiz and Notes tabs:
- **Summarise a page** in 3 to 5 bullets you can edit into your own words.
- **Ask about this page**, or press **Explain** on highlighted words. Calculations come step by step with the reason for each step.
- **Formulas on their own lines,** typeset with KaTeX (bundled, so it works offline).
- **Diagrams.** Ask for one, or tick *Add a diagram*, and the answer comes with a labelled drawing. The model draws SVG; the app keeps only drawing elements and shows it as an image, so nothing in it can run.
- **Quiz me:** 5, 10 or 15 multiple-choice questions, easy to hard, marked like a script with green ticks, red crosses and a circled score.

**Exam mode**
- A timed exam on a whole lecture note: 20, 40 or 60 questions, multiple choice with an optional written section, a chosen difficulty and time limit.
- **Past questions:** add a past paper and new questions follow its style and difficulty without copying it.
- The notes close and a timer runs; answers save as you go, and the paper is handed in when time is up.
- Multiple choice is marked on the laptop at once; written answers are marked by the AI against a model answer. Results show the grade (A to F), a tick or cross per question, the right answer, a tip for each missed question, and *Explain this more* for a fuller explanation.

**Offline and data**
- **Offline queue** that survives a reload and sends itself when the internet is back, with *Answer on this laptop now* as an option.
- **Badge on every answer** and a **data-saved counter.**
- **Installable, and opens offline** after one visit (service worker). Documents, notes and results stay in the browser (IndexedDB); nothing is uploaded when you open a file.

## Requirements

- Node.js 22 or newer
- Desktop Chrome 148 or newer for on-device AI (other browsers still work through the cloud)
- For Gemini Nano on your machine: Windows 10/11, macOS 13+ or Linux, at least 22 GB free disk space, and either a GPU with more than 4 GB VRAM or 16 GB RAM with 4+ CPU cores. See [Chrome's hardware requirements](https://developer.chrome.com/docs/ai/get-started).
- A Firebase project (the free Spark plan is enough)

## Setup

1. **Clone and install**

   ```powershell
   git clone https://github.com/SeyiBuilds/hybrid-study.git
   cd hybrid-study
   npm install
   ```

2. **Create the Firebase project**
   - In the [Firebase console](https://console.firebase.google.com/), create a project (Google Analytics is not needed).
   - Go to **AI Services > AI Logic**, click **Get started** and choose the **Gemini Developer API**.
   - In **Project settings > General > Your apps**, register a **Web** app (`</>` icon).

3. **Add your config**

   ```powershell
   Copy-Item .env.example .env
   ```

   Fill in `.env` with the values from the web app's `firebaseConfig`.

4. **Run it**

   ```powershell
   npm run dev
   ```

   Open http://localhost:5173 in Chrome.

   On Windows you can instead double-click `start-dev.cmd`, which runs the dev server in its own window. If PowerShell says "running scripts is disabled on this system", use `npm.cmd` instead of `npm` (for example `npm.cmd run dev`).

5. **Register the App Check debug token**
   - Open Chrome DevTools (F12) > Console and copy the value after `Firebase App Check debug token:`.
   - In the Firebase console, go to **Security > App Check > Apps**, open the menu next to your web app, choose **Manage debug tokens** and add it.
   - Reload the page. Keep this token private; it is stored only in your browser.

6. **Get the on-device model**
   - In Chrome DevTools on the app page, run:
     ```js
     await LanguageModel.availability({expectedInputs:[{type:'text',languages:['en']}],expectedOutputs:[{type:'text',languages:['en']}]})
     ```
   - `available` means ready. If it says `downloadable`, open **Connection details** from the status in the top bar and click **Download the on-device model**. Progress is also visible at `chrome://on-device-internals`.

## Deploy to Firebase Hosting

The hosted app is a static build (`dist/`) with a service worker, so it opens offline once it has been visited.

1. **App Check for the hosted site.** Browsers outside your machine have no debug token, so the hosted build uses reCAPTCHA Enterprise (free up to 10,000 checks a month, no billing account needed):
   - In the [Google Cloud console](https://console.cloud.google.com/security/recaptcha) for your Firebase project, create a **Website** key. Add your hosting domains (`<project-id>.web.app` and `<project-id>.firebaseapp.com`) and leave "Use checkbox challenge" off.
   - In the Firebase console, go to **Security > App Check > Apps**, choose your web app, pick **reCAPTCHA Enterprise** and paste the key.
   - Put the key in `.env` as `VITE_RECAPTCHA_ENTERPRISE_SITE_KEY`. It is a public site key, not a secret.
2. **Sign in and choose the project** (once):

   ```powershell
   npx firebase login
   npx firebase use --add
   ```

3. **Deploy:**

   ```powershell
   npm run deploy
   ```

   The app is then live at `https://<project-id>.web.app`.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server on http://localhost:5173 |
| `npm run build` | Type-check and build for production into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Lint with oxlint |
| `npm run deploy` | Build and publish to Firebase Hosting |

## Project structure

```
src/
  firebase.ts                  Firebase app and App Check
  ai/
    client.ts                  Firebase AI Logic model pairs, on-device availability, streaming
    router.ts                  Per-request on-device or cloud decision, fail-over, usage
    routerConfig.ts            Router thresholds
    difficulty.ts              Simple or hard, judged from a question's wording
    deviceSpeed.ts             One-off speed check of the on-device model
    queue.ts                   Offline queue, saved on the device
    jobs.ts                    AI requests in progress, kept alive across page turns
    routeLog.ts                Recent routing decisions and their reasons
    prompts.ts                 Prompts sized for Gemini Nano's on-device limits
    summaries.ts · asks.ts     Page summaries and questions
    quiz.ts · quizzes.ts       Quiz schema, validation, writing and saving
    examFormat.ts · exams.ts   Exam schemas and grades; writing in batches, marking, explaining
  lib/
    network.ts                 Connection quality and internet reachability
    dataLedger.ts              Data saved and data used
    useOnDeviceStartup.ts      Model warm-up and the background speed check
    useQueueFlusher.ts         Sends the queue when the internet is back
    pdf.ts · importPdf.ts      pdf.js loading, text extraction, page rendering
    pageText.ts · symbols.ts   Clean page text; repair of old PDF symbol encodings
    diagram.ts                 Cleans AI-drawn SVG and turns it into a safe image
    library.ts                 IndexedDB storage
  components/                  Page view, reader bar, study sheet tabs and sections, rich text
  screens/                     Library, Reader, Exam, Connection details
```

## Tech stack

Firebase AI Logic (`firebase/ai`, hybrid inference with Gemini Nano and Gemini), Firebase App Check (reCAPTCHA Enterprise), Firebase Hosting, Chrome's Prompt API, React, TypeScript, Vite, Tailwind CSS, pdf.js, KaTeX, Workbox (via vite-plugin-pwa), IndexedDB. Fonts (Archivo, Literata) are self-hosted from the build.

## Built during the hackathon

All code in this repository was written during #BuildHybridAI 2026, starting with the first commit on 15 November 2026. No earlier code was reused.

## License

[Apache 2.0](LICENSE)
