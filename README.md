<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img alt="Michael Lynn — Software Engineer at SpaceXAI" src="assets/hero-light.svg" width="100%">
</picture>

**[mlynn.org](https://mlynn.org)** · **[Writing](https://mlynn.org/blog)** · **[Speaking](https://mlynn.org/speaking)** · **[LinkedIn](https://www.linkedin.com/in/mlynn/)** · **[X](https://twitter.com/mlynn)**

</div>

<br>

I'm a software engineer at SpaceXAI, working on GTM, revenue operations, and the internal
tools Customer Success runs on. Alongside that: fifteen years of talks, workshops, and
open-source projects, and I still do the advocacy and advisory work.

The through-line is the same either way. Build the thing that makes a system legible to
the person who has to act on it. What a read costs. Where a model's confidence stops
meaning anything. Whether a trading idea still holds up on data it never saw. The
projects below are the public half of that.

---

## Strategy Lab

**Test a trading idea with pretend money before it costs you anything.** Write the idea as
explicit rules, backtest it on ten years of daily prices with real costs, run it forward
on play money, and ask a local model on your Mac what happened. It never places an order.

<a href="https://mlynn.org/projects/strategy-lab">
  <img src="https://raw.githubusercontent.com/mrlynn/strategy-lab/main/docs/media/strategy-lab-demo-poster.jpg" alt="Strategy Lab in 87 seconds: click to watch the demo" width="100%">
</a>

I built it because the retail backtesting sites I tried wouldn't tell me how they filled
orders, and a strategy that looks great because the simulator bought at the day's low
isn't telling you anything. Here, rules are checked after the close and fill at the next
open plus slippage and commission. There are tests that delete every day after day N and
check nothing on day N changes. Every run holds back the last 30% of its dates as a test
period, and the result page says plainly when a strategy falls apart there, or when just
holding SPY would have done better (it usually would have).

Around that: a nightly signals page, play-money pots, a market hub, a "thinking of
buying?" check that finds the days that looked most like today, Congress trades parsed
from the House and Senate filings, and Ask AI running on Ollama, where every number the
model cites comes from a fact sheet the app computed first.

[**Website**](https://strategy-lab.mlynn.dev) · [**Watch the demo**](https://mlynn.org/projects/strategy-lab) · [**Set it up**](https://github.com/mrlynn/strategy-lab/tree/main/docs/setup) · [**Repo**](https://github.com/mrlynn/strategy-lab)

<sub>TypeScript · Next.js · Material UI · MongoDB time series + a job-queue worker · Ollama · Electron Mac app · Alpaca, FRED and SEC EDGAR data. Not financial advice.</sub>

---

## LanceScope

**A workbench for reading LanceDB datasets.** Schema, versions, indices, fragments and
rows, with the byte cost of every read shown as you go.

<a href="https://github.com/mrlynn/lancescope">
  <img src="https://raw.githubusercontent.com/mrlynn/lancescope/main/docs/assets/console-blob-ratio.png" alt="The LanceScope console: a video_blob column marked BLOB — SIDE FILE, 2.65 GB in side files against 69.8 KB of ordinary Lance files, and a finding explaining that the manifest cannot see them." width="100%">
</a>

A Lance table can hold 2.65 GB of video while a search over it reads none of it. The bytes
a search touches and the bytes a table holds live in different files, and almost nothing
shows you both. This does, and then ten rules over the metadata say what they already
know, each carrying the numbers it was derived from. No model is asked.

[**Website**](https://lancescope.mlynn.dev) · [**Live console**](https://demo.lancescope.mlynn.dev/console) · [**Docs**](https://lancescope.mlynn.dev/docs) · [**Repo**](https://github.com/mrlynn/lancescope)

<sub>Python 3.12 · FastAPI · Next.js 16 · 8 pinned Lance readers on ghcr.io · 8 read-only MCP tools · a signed macOS app</sub>

---

## Claude Triage API

**Learn the Claude API by building a real support-triage service.** Structured outputs,
tool use, streaming, prompt caching and evals across eleven labs, with a Python track, an
instructor kit, and a storefront where your own words get classified live.

<table>
<tr>
<td width="50%">
<a href="https://northwind.mlynn.dev">
  <img src="https://raw.githubusercontent.com/mrlynn/claude-triage-api/main/assets/readme/shop.jpg" alt="The Northwind Outfitters storefront: a tent pitched at sunrise under the headline Gear that outlasts the trip." width="100%">
</a>
<sub><b>The shop.</b> File a ticket and watch it get triaged, then try to break the classifier.</sub>
</td>
<td width="50%">
<a href="https://triage.mlynn.dev/playground">
  <img src="https://raw.githubusercontent.com/mrlynn/claude-triage-api/main/assets/readme/playground.jpg" alt="The model matrix comparing models on accuracy, cost, latency and calibration gap." width="100%">
</a>
<sub><b>The playgrounds.</b> Seven of them, rendering real runs rather than illustrations of runs.</sub>
</td>
</tr>
</table>

The scenario is a company with 4,100 support tickets a week and an incident where a
child's injury report sat unrouted for three days because it opened with "probably
nothing." Every design decision traces back to that page.

[**Take the course**](https://triage.mlynn.dev) · [**Visit the shop**](https://northwind.mlynn.dev) · [**Watch the intro**](https://youtu.be/fhsAmotYggs) · [**Repo**](https://github.com/mrlynn/claude-triage-api)

---

## Mac apps

Most of what I've built this fall runs natively on a Mac.

| | |
|---|---|
| [**Lozenge**](https://lozenge.ai) | A teleprompter that follows your voice through the script, hidden from screen capture |
| [**FaceSwap**](https://macfaceswap.com) | Hide or swap your face live and hand it to Zoom, Meet or FaceTime as an ordinary camera |
| [**Fiscal Quarter**](https://fq.mlynn.dev) | Where you are in the fiscal quarter, in the menu bar, with widgets. Open source |
| [**ArtFrame**](https://artframe.mlynn.dev) | Museum paintings in 4K as your Google TV screensaver, set up from a Mac app |
| [**Latch**](https://mlynn.org/projects/latch) | Touch ID, iPhone or PIN lock on any Mac app you choose. Not released yet |
| [**StillPoint**](https://stillpoint.mlynn.dev) | Meditation that starts with one breath. A web app that installs to your iPhone |

---

## Also on the bench

| | |
|---|---|
| [**VAI**](https://vaicli.com) | RAG pipelines on Voyage AI embeddings and Atlas Vector Search: `npm i -g voyageai-cli` |
| [**NetPad**](https://netpad.io) | Forms, workflows and conversational AI on MongoDB Atlas |
| [**Cursteroids**](https://mlynn.org/projects/cursteroids) | A job description you play as an Asteroids-style game |
| [**MermaidGPT**](https://mlynn.org/projects/mermaid-gpt) | Mermaid diagrams from a sentence |
| [**mongodb-erd**](https://github.com/mrlynn/mongodb-erd) | Entity-relationship diagrams inferred from a live MongoDB database |

[**All projects →**](https://mlynn.org/projects)

---

## Speaking, teaching, and the podcast

200+ talks, 50K+ developers, and a strong preference for the kind where everyone opens a
terminal. **AWS re:Invent**: a lightning talk on the evolution of data to intelligence.
**MongoDB Developer Days**: hands-on training, run worldwide. **The MongoDB Podcast**:
co-host, on AI, developer tools, and databases.

If you have something to build or want to dig into a collaboration:
[**book a time →**](https://mlynn.org)

---

<div align="center">
<sub><i>The best way to learn a technology is to build something real with it.</i></sub>
</div>
