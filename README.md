### Alexander Campos

I work in regulated finance operations by day and build small checking and local-first tools around language models at night. Most of my repos share one habit: put the check in code, keep private context on your own machine, and leave what broke in the log.

[campos.works](https://campos.works) · [Research](https://campos.works/research) · [alex@campos.works](mailto:alex@campos.works)

#### Small tools you can run on a laptop

- [`slop-cop`](https://github.com/notaprompt/slop-cop): Checks drafts before publishing. Catches lazy phrasing first, then runs stripped text sequentially past 4-bit Qwen3.5-9B and Gemma 4 E4B on Apple Silicon inside a ~6 GB RAM budget.
- [`learn-loop`](https://github.com/notaprompt/learn-loop): Point your coding agent at your own notes, play an adaptive quiz in one HTML file, and let it write the next round from the questions you were sure about and missed.
- [`assay`](https://github.com/notaprompt/assay): Local TypeScript workbench for writing adversarial finance evaluations. Keeps reference foils separate from shipped rubric fields at compile time and checks weighted pass-rate math on export.
- [`voice-widget`](https://github.com/notaprompt/voice-widget): Local macOS transcription widget in Swift over `whisper.cpp`. Click to record, click to stop, text on clipboard. Audio never leaves the machine.
- [`agent-seo`](https://github.com/notaprompt/agent-seo): Drop-in templates and validation checklist for making a website readable to agents (`agent.json`, `llms.txt`, JSON-LD).

#### Systems and memory experiments

- [Cloud Backoffice](https://campos.works/projects/cloud-backoffice): Reference architecture for a $0/mo Cloudflare Workers, D1, and Workers AI operating loop with atomic SQLite deduping, a 4-second bounded edge classifier behind deterministic circuit breakers, and voice/alert failover (write-up and architecture diagram on site).
- [`forgeframe-mcp`](https://github.com/notaprompt/forgeframe-mcp): Local boundary proxy and SQLite memory graph over MCP. Scrubs personal data on localhost before cloud calls and exports filtered configs across 11 coding harnesses. ([project notes](https://campos.works/projects/forgeframe))
- [`creature-dreams`](https://github.com/notaprompt/creature-dreams): Personal memory, offline sleep consolidation, and local fine-tuning experiments on a Mac, including a 48-hour correction replay and an offline HTML demo.
- [`guardian`](https://github.com/notaprompt/guardian): Earlier Electron prototype that proved the local workspace and reframing-detection loop before ForgeFrame.
- [`distillery-intake`](https://github.com/notaprompt/distillery-intake): Phone-to-laptop reading queue using local Whisper and Ollama to filter links before anything enters memory.
- [`acampos.dev`](https://github.com/notaprompt/acampos.dev): Source for [campos.works](https://campos.works) (Astro, vanilla JS, WebGL2, 1-bit Bayer dither marks).

#### Research and empirical audits

- [`assistant-axis-drift`](https://github.com/notaprompt/assistant-axis-drift): Pre-registered audit measuring how persistent memory and model updates shift assistant behavior across 21 months of chats and 1,152 public model turns. [Interactive lab](https://campos.works/research/assistant-axis-drift) · [14-page PDF](https://campos.works/papers/assistant-axis-drift.pdf) · [Zenodo DOI](https://doi.org/10.5281/zenodo.25028742)
- [Claims, capacity, and collateral](https://campos.works/research/claims-capacity-collateral): Working note and 36-month cash impairment model tracing compute commitments to working power and cash.
- [`golem`](https://github.com/notaprompt/golem), [`vaultql`](https://github.com/notaprompt/vaultql), [`judgment-kernel`](https://github.com/notaprompt/judgment-kernel), [`arena`](https://github.com/notaprompt/arena): Smaller experiments in local interpretability, credit-union SQL checks, routing rules, and interview evaluation.
