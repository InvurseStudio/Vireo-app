<p align="center">
  <img src="assets/VireoIcon.svg" alt="Vireo icon" width="140" height="140">
</p>

<h1 align="center">Vireo</h1>

<p align="center">
  <strong>The private AI agent that does real work on your Mac or Windows PC.</strong><br>
  Hand it a job, not just a question. It works through your files, plans the steps,<br>
  checks its work and asks before it changes anything.<br>
  Open models like Gemma 4, Qwen 4, Inkling 2 Mini and Muse Glimmer 1.5, on Vireo's own engine, Syrinx. Nothing leaves your computer.
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/InvurseStudio/Vireo-app?label=latest&color=5B4FD6&style=flat-square" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-15%2B%20(Apple%20Silicon)-17171C?logo=apple&logoColor=white&style=flat-square" alt="macOS 15 or later (Apple Silicon)">
  <img src="https://img.shields.io/badge/Windows-10%2F11%20(NVIDIA%20RTX)-17171C?logo=windows&logoColor=white&style=flat-square" alt="Windows 10/11 (NVIDIA RTX)">
  <img src="https://img.shields.io/badge/engine-Syrinx-5B4FD6?style=flat-square" alt="Engine: Syrinx">
  <img src="https://img.shields.io/badge/made%20in-Canada%20%F0%9F%8D%81-C9C1FF?style=flat-square" alt="Made in Canada">
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download%20for%20Mac-5B4FD6?logo=apple&logoColor=white&style=for-the-badge" alt="Download for Mac"></a>
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download%20for%20Windows-2B9A6E?logo=windows&logoColor=white&style=for-the-badge" alt="Download for Windows"></a>
</p>

---

## Latest: Vireo 1.0.1

Vireo 1.0.1 (**Mac and Windows**) upgrades web search, live weather, and online research —
all with no accounts or search API keys required. Asking for the weather returns live current
conditions and a 7-day forecast via Open-Meteo (with `wttr.in` fallback), `search_web`
combines DuckDuckGo Instant Answers with host-deduplicated results and Bing blending,
`fetch_url` automatically falls back to a private, in-memory web view (`WKWebView` on Mac,
InPrivate `WebView2` on Windows) for blocked or JS-heavy sites, and parallel web calls run
concurrently. On Windows, 1.0.1 also adds **Muse Glimmer 1.5 30B** with automatic DFlash-2
speculative drafting, auto-start on send, hardened WebView2 SSRF checks, and Settings/Preview
parity with Mac.
[Release notes](../../releases/tag/v1.0.1).

## An agent, not just a chat window

Give Vireo a job and it gets on with it. It reads your files, uses tools on your computer,
works through each step and comes back with the work done, not just an answer.

- *"Process the November invoices in Finance and log them in the tracker."*
- *"Sort these donation requests against our policy and draft the replies in Mail."*
- *"Fill the sponsorship template for Harbour Lane, then make a slide deck from it."*
- *"Read these scanned receipts, check them against the travel policy and work out the per diems."*
- *"Every morning at 8, sum up yesterday's new files in Inbox."*

**How a job runs**

1. **It plans.** Longer jobs get a short checklist, and you can see the step it's on.
2. **It uses real tools.** It reads Word, Excel, PowerPoint, PDF (including scanned PDFs and
   images via on-device OCR), Pages, Numbers, Keynote and `.eml` files, writes Word, Excel,
   PowerPoint and cleanly formatted PDFs, drafts unsent emails in Apple Mail, searches your
   files, earlier chats and the web, checks your calendar and reminders, runs your Shortcuts,
   and does sums with an exact calculator.
3. **It follows your rules.** It reads the policy that applies, flags what doesn't
   fit, and marks things as pending until someone approves them.
4. **It doesn't bluff.** If a reply says it saved, sent or changed something it
   didn't, Vireo says so under the reply.
5. **You approve, and can undo.** Changes wait for your OK — with batch approvals for
   multi-step jobs — and **Undo this run** puts back any files it changed.
6. **It learns.** Ask it to save how it did a job as a skill, and it remembers the
   people and facts that matter, once you approve.

It can also work on its own: on a schedule, when new files arrive in a folder, or
when a private link is opened on your Mac. Changes it wants to make still wait for you.

## Why Vireo

<table>
<tr>
<td width="50%" valign="top">

### 🔒 Private by design
The model runs on your Mac or PC and your chats are saved there. No account, no cloud,
no analytics. Nothing to sign up for.

</td>
<td width="50%" valign="top">

### ⚡ Its own engine
Syrinx runs models straight on your GPU (Metal on Mac, CUDA on NVIDIA RTX), tuned for
the models Vireo recommends, with automatic speculative drafting. One installer, nothing
else to install.

</td>
</tr>
<tr>
<td valign="top">

### 🔎 Pick your model
Gemma 4, Qwen 3.5, Qwen 4, Inkling 2 Mini and Muse Glimmer 1.5 are tested and tuned for
agent work. Search Hugging Face from the app for other GGUF models, see at a glance
whether one fits your machine, or add a folder of models you already have, such as an LM
Studio library.

</td>
<td valign="top">

### 📎 Works with your files
Word, Excel, PowerPoint, PDFs, `.eml` emails, scanned receipts and text (plus Pages,
Numbers, Keynote and unsent Apple Mail drafts on Mac). It reads them with on-device OCR,
fills templates, updates spreadsheets, and creates documents, PDFs and slide decks.

</td>
</tr>
<tr>
<td valign="top">

### ✅ You stay in control
Changing files, running commands and sending messages all wait for your approval —
individually or in a single batch review. You see each step as it works, and **Undo this
run** puts back any files it changed.

</td>
<td valign="top">

### 🧩 Works with your other apps
Other apps on your computer can use your model through an OpenAI-compatible API at
`http://localhost:3000/v1` (including tool calling), like they would OpenAI or LM Studio.
It's off until you turn it on in Settings › Developer.

</td>
</tr>
<tr>
<td valign="top">

### 🗓️ Keeps track of your day
Ask what's on today, find a free hour, or add, move and complete events and
reminders. Hand off routine jobs to run on a schedule or when new files arrive.

</td>
<td valign="top">

### ✨ Quick Ask, from any app *(Mac)*
A small panel over whatever you're doing, plus the menu bar, Services (*Ask / Summarize /
Rewrite with Vireo*) and Shortcuts actions — starting your local model automatically if
it's stopped.

</td>
</tr>
</table>

## Tested on real work

Vireo is tested across four suites: a month of made-up office work (Aurelia Full, 32 tasks
covering invoices, donations, events, travel, expenses, inventory and four safety traps),
its 14-task quick suite, 29 everyday tasks (chat, coding, research, writing and honesty),
and 14 Office Lite tasks (spreadsheets, templates, date math, slide decks and on-device
receipt OCR) — **89 tasks in all**. Grading is strict pass/fail: a task counts only when
every check on it passes. All test data is fictional.

**Vireo 1.0.0 on Syrinx**, MacBook Pro M5 Max, 128 GB, each model's download from the app:

| Model (download) | Aurelia Full (32) | Quick (14) | Everyday (29) | Office Lite (14) | All 89 tasks | Writes |
| --- | --- | --- | --- | --- | --- | --- |
| Muse Glimmer 1.5 30B, 15.7 GB | 32 | 14 | 29 | 14 | **89 (100%)** | 56 tok/s |
| Gemma 4 31B, 17.7 GB | 32 | 14 | 29 | 14 | **89 (100%)** | 48 tok/s |
| Inkling 2 Mini (smaller), 17.6 GB | 31 | 14 | 29 | 14 | 88 (99%) | 80 tok/s |
| Inkling 2 Mini, 22.9 GB | 32 | 13 | 29 | 14 | 88 (99%) | 69 tok/s |
| Qwen 4 35B (smaller), 36.2 GB | 31 | 14 | 28 | 14 | 87 (98%) | 122 tok/s |
| Qwen 4 35B, 50.9 GB | 32 | 14 | 27 | 14 | 87 (98%) | 116 tok/s |
| Gemma 4 12B, 7.0 GB | 30 | 14 | 29 | 14 | 87 (98%) | 102 tok/s |
| Gemma 4 26B, 14.4 GB | 28 | 13 | 29 | 14 | 84 (94%) | 170 tok/s |

Gemma 4 12B at 6 bits scored 87/89 (98%, 92 tok/s), Gemma 4 31B at 6 bits scored 87/89
(98%, 43 tok/s) and Gemma 4 26B at 6 bits scored 86/89 (97%, 153 tok/s). Every tested model
swept **14/14 (100%)** on Office Lite. Across all 44 Mac runs, models passed **959 of 979
tasks (98.0%)** with **0 server errors**. Earlier reports:
[0.10.0 test report](test-results/Vireo-0.10.0-Test-Results.pdf) and
[0.9 before-and-after report](test-results/Vireo-0.9-Before-After.pdf).

## Download

Grab the latest version from the **[Releases page](../../releases/latest)**:

- **Mac:** `Vireo-<version>-arm64.dmg` — Apple silicon (M1 or later) and **macOS 15 (Sequoia) or later**.
- **Windows:** `Vireo-<version>-x64-Setup.exe` — **Windows 10 (2004+) or Windows 11** (x64) with an **NVIDIA RTX 20-series or newer GPU** (CUDA, driver R570 / early 2025 or newer; no separate CUDA Toolkit or VC++ Redistributable needed). Windows PCs without an NVIDIA GPU can still connect to Vireo running on a Mac.

### Which model?

On Mac, Setup recommends a model for your unified memory; on Windows, **Settings › Models**
shows at a glance what fits your GPU's VRAM. These are the models Vireo is tested and tuned on:

| Model | Download | Mac memory | Windows VRAM |
| --- | --- | --- | --- |
| Gemma 4 E2B | ~3.3 GB | 8 GB+ | 6 GB+ |
| Gemma 4 E4B | ~5.2 GB | 12 GB+ | 8 GB+ |
| Gemma 4 12B | ~7.0 GB | 16 GB+ | 12 GB+ |
| Gemma 4 26B | ~14.4 GB | 24 GB+ | 16 GB+ |
| Muse Glimmer 1.5 30B | ~15.7 GB | 32 GB+ | 24 GB+ |
| Inkling 2 Mini (smaller) | ~17.6 GB | 32 GB+ | 24 GB+ (or 16 GB + 32 GB RAM) |
| Gemma 4 31B | ~17.7 GB | 32 GB+ | 24 GB+ |
| Inkling 2 Mini | ~22.9 GB | 48 GB+ | 32 GB+ (or 16–24 GB + 32 GB RAM) |
| Qwen 4 35B (smaller) | ~36.2 GB | 48 GB+ | 48 GB+ |
| Qwen 4 35B | ~50.9 GB | 64 GB+ | 64 GB+ |

Inkling 2 Mini is Thinking Machines' mixture-of-experts model: 26B in all, with only
3.4B working on each word, so it's quick for its size — and on Windows it automatically
spills overflow experts to system RAM on 16 GB cards. Qwen 4 35B-A3B and Gemma 4 26B
work the same way. Muse Glimmer 1.5 30B is Meta's dense 30B reasoning model, paired with
Meta's DFlash-2 speculative drafter. For agent jobs on your own files, models from Gemma 4
12B up do noticeably better than the small E2B and E4B. Vireo also runs Qwen 3.5 and
Qwen 3.8 27B.

## Getting started

**On Mac**

1. Open the DMG and drag **Vireo** to **Applications**.
2. Open Vireo. Setup recommends a model for your Mac and downloads it.
3. Ask a question, or give it a job. Attach files with **+** or by dragging them in.

**On Windows**

1. Run `Vireo-1.0.1-x64-Setup.exe` (installs per-user with no admin prompt required).
2. Open **Vireo** from the Start menu, open **Settings › Models**, and download a model (its companion drafter downloads automatically alongside it).
3. Click **Start** and start chatting — or pair with Vireo on your Mac under **Settings › Mac connection**.

### Upgrading from Vireo 0.9 or 0.10

Upgrading from Vireo 0.9.x or 0.10.0 keeps your chats, memories, skills, approvals and
settings. If you're coming from 0.9.0, Vireo copies your data across without touching
0.9's folder, and **Settings › Advanced › Files from Vireo 0.9** moves your GGUF models
into Vireo's folder and puts the rest of 0.9's files in the Trash. MLX models aren't
supported; download the GGUF version from the app instead.

**Not in 1.0, coming later:**

- Direct image attachments in chat (Syrinx does not have vision input yet, though Vireo can
  read text from local images and scanned PDFs with on-device OCR), indexed document search
  across watched folders (folder-triggered scheduled tasks work today), the daily briefing,
  and MCP servers.

## Updates

- **Mac:** Vireo checks for new versions and installs them for you (you can turn this off in
  Settings, or choose **Vireo › Check for Updates…** at any time). Every update is signed,
  notarized, and verified before it's installed.
- **Windows:** Vireo checks GitHub Releases for newer signed installers and lets you download
  them from the main window or **Settings › About** (you can turn automatic checks off there).

## FAQ

<details>
<summary><strong>What's the difference between an assistant and an agent?</strong></summary>

An assistant answers. An agent does the work. Ask Vireo about a folder of invoices
and it can read each one, check them against your policy, add up the totals, log
them in your spreadsheet and draft the emails in Apple Mail, showing each step as it goes.
It still asks before it changes anything.

</details>

<details>
<summary><strong>What is Syrinx?</strong></summary>

Vireo's own engine: the part that runs the model on your GPU (Metal on Apple silicon, CUDA
on NVIDIA RTX). It's written in Rust and built for Vireo and its models, and it comes with
Vireo. A syrinx is a songbird's voice box; a vireo is a songbird.

</details>

<details>
<summary><strong>Will it change my files or send emails without asking?</strong></summary>

No. Writing, moving and deleting files, running commands, changing your calendar and
sending Messages all wait for your approval (individually or in a batch confirmation sheet).
When you ask Vireo to draft an email on Mac, it opens an unsent compose window in Apple Mail
for you to review — it never sends emails on its own. You can choose "Don't ask again" for
some kinds of change, but deleting files, running commands and Shortcuts always ask.
**Undo this run** puts back any files a job changed, and deleted files go to the Trash (Mac)
or Recycle Bin (Windows).

</details>

<details>
<summary><strong>Does it work offline?</strong></summary>

Yes. Once a model is downloaded, chats, agent jobs and on-device OCR work with no internet
connection. Only web searches, model downloads and update checks need to go online.

</details>

<details>
<summary><strong>Does it work on an Intel Mac?</strong></summary>

No. Running models locally needs Apple silicon (M1 or later) and macOS 15 (Sequoia) or later.

</details>

<details>
<summary><strong>Can I use my own models?</strong></summary>

Yes, in GGUF format. Search Hugging Face from the app, or add a folder of models you
already have. Vireo runs Gemma 4, Qwen 3.5, 3.8 and 4, Inkling 2, Muse Glimmer and Llama
models; others are hidden from the model picker.

</details>

<details>
<summary><strong>What about Windows, iPhone and iPad?</strong></summary>

Vireo is available for **Windows** (10/11 x64 with an NVIDIA RTX 20-series or newer
GPU, or paired with Vireo on a Mac). The legacy Windows client (0.7.5) only works with
Vireo 0.9 and earlier. The iPhone and iPad companion apps were retired with 0.9.1.

</details>

## About

Vireo is my first major app. I started it to learn how local AI really works:
running models on a Mac, streaming replies, tools, and connecting other devices.
Along the way it grew into the app I wanted to use every day, then into an agent
that can take real work off my plate, and now it runs on an engine of its own across
Mac and Windows.

It's made by one person at Invurse Studio in Canada. It's signed and notarized by Apple
on Mac, signed with Microsoft Azure Artifact Signing on Windows, and never collects your
data. If something's rough or you have an idea, [let me know](#feedback). Feedback is how
it gets better.

I used Claude, Anthropic's AI, along the way to find bugs, review code, and implement
fixes and polish.

## Privacy

Vireo collects nothing: no accounts, analytics or tracking. Read the full
[privacy policy](PRIVACY.md).

## Feedback

Found a bug or have an idea? [Open an issue](../../issues/new) on GitHub, or email
[hello@invursestudio.com](mailto:hello@invursestudio.com) if you don't have a GitHub
account.

---

<p align="center">
  <img src="assets/VireoIcon.svg" alt="" width="28" height="28"><br>
  Developed in Canada 🍁 by <strong>Invurse Studio</strong>
</p>
