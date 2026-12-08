# Nagikolab — Developer Portfolio

[日本語版はこちら (README.ja.md)](README.ja.md)

I am an independent developer building multi-AI tools, working mainly from an iPhone.

This page describes projects that are still in progress. Their source repositories are private at this stage, so this repository contains descriptions only: no source code, commit history, or internal documents.

For each project I separate three things:

- **Built**: the component exists.
- **Verified**: I have checked it, and I say how.
- **Not yet done**: planned or still open.

## Multi-AI Meeting Room

**Status: in development and verification. Not publicly released. Not a hosted product.**

A personal, human-chaired environment designed so that models from several providers can take part in the same meeting. The same setup is also meant to serve as a test bench for comparing how the models behave under the same conditions.

The human chair decides when a real provider may be contacted. Offline and dummy paths work without any paid traffic.

**Built**

- A PWA served by a Cloudflare Worker, developed and used mainly on an iPhone.
- A meeting interface with several AI seats, with export and import of meeting logs.
- A separate adapter for each provider: Anthropic, OpenAI, Google, and xAI. Request and response handling is kept explicit per provider so it can be tested.
- A free local dummy path for use when live mode is off.

**Checks before a live call**

Before a real provider is contacted, the candidate build checks:

- a per-provider switch that must be turned on explicitly;
- that the provider's secret is present;
- that the model matches the built-in price table;
- limits on input and output size;
- daily and per-session limits on call count and on estimated cost.

If a switch or a secret is missing, the call is refused. There is no automatic retry, and a failed attempt still counts against the limits.

These checks are meant to lower the chance of unintended traffic and spending. They are not a guarantee, and an estimated cost is not the provider's billing record.

**Deployed build and candidate build**

- The Worker that is deployed today is an earlier build. It does not contain the Google and xAI adapters. Its source was read back from Cloudflare and matched the reference copy byte for byte (2026-11-22).
- The build that contains all four adapters is a candidate. It has not been deployed.

**Provider status**

| Provider | Adapter | Live checks so far |
| --- | --- | --- |
| Anthropic | Frozen after audit | Real-API smoke test #1 passed on the first run (2026-11-11). This says nothing about answer quality. |
| OpenAI | Frozen baseline adapter, present in the candidate build | After an expired credential was refreshed, the real Responses API smoke test succeeded (2026-10-29). This is not a paid end-to-end result for the candidate build as a whole. |
| Google | Frozen after audit | Live smoke test passed. One paid request through the candidate build was accepted (2026-11-26). |
| xAI | Frozen after audit | Live smoke test passed. One paid request through the candidate build was accepted (2026-12-02). Its evidence was archived, and the archive passed an acceptance review (2026-12-07). |

**What these results show, and what they do not**

- A smoke test pass shows that the frozen adapter completed the intended live path once.
- An accepted paid request shows what the test harness observed for that single run.
- Neither result says anything about answer quality, or proves which model the provider actually served.
- The Google and xAI paid requests ran the candidate build in a local test harness with a stand-in for the usage store. They did not go through the deployed Worker, so they do not prove how the deployed storage behaves.
- Evidence for a provider does not mean that provider is switched on in the deployed app. Switching a provider on is a separate decision.

**Not yet done**

- Deploying the candidate build.
- A meeting in which live models from several providers all take part in the same session. The seats and the adapters exist, but this has not been verified yet.
- Any public release.

### xAI (Grok) adapter

This is the most recent adapter, and the one built most strictly.

1. **Design.** A written design check came before any code. It fixed the endpoint, the model, and the limits, and a different model audited it.
2. **Implementation.** The adapter has its own transport for the xAI API and does not reuse another provider's transport code. It was built and tested offline first.
3. **Audit.** A model that did not write the code audited the implementation. Adversarial reviews followed, each on a set topic such as provenance or mismatches between the written contract and the code. Findings were fixed or recorded as open.
4. **Live API.** A first live smoke test passed. Later, one paid request through the candidate build was accepted. The evidence of that run was archived unchanged, and the archive passed an acceptance review.

Still open: deploying the candidate build, and the decision to switch the xAI seat on.

### How it is built

Different AI models hold separate roles in the development process: writing specifications, implementing, and auditing. I act as chair and make the final decisions. The models' outputs are review material, not authority.

- In the Meeting Room's provider-integration work, a change was accepted only after a model that did not write it had audited it and its automated tests had passed.
- Accepted files are frozen and their SHA-256 hashes are recorded. Comparing hashes shows whether a frozen file has changed. It detects changes; it does not prevent them.
- Records are only added. A correction is written as a new record, and the old one is left as it was.
- Any action that costs money needs my approval first. A successful run is not permission to merge, deploy, switch a provider on, or repeat a paid call.

## Othello cartridge

**Status: playable and tested on a real iPhone. Connected to the Meeting Room in one direction only.**

A small Othello game in a single HTML page. It is a separate app from the Meeting Room. The plan is to keep games and other tools outside the Meeting Room as "cartridges" that hand over their results in a fixed JSON format.

**Verified on a real iPhone**

- Playing a full game. The game allows legal moves only, handles passes, and ends the game by rule.
- Exporting the game record.
- Importing that record into the Meeting Room. The Meeting Room replays the record against the rules and rejects it if anything is inconsistent.

**Integration status**

- The connection is one-way, from the cartridge to the Meeting Room, and manual: export, then import.
- The Meeting Room stores a validated record but does not yet show it or use it in a meeting.
- AI seats do not yet play, advise, or comment on games. Parts of an advice path exist and pass offline tests, but they are not connected to live models.

## Emergency Memo

**Status: pre-release. Tested on a real iPhone. Not yet open to the public.**

An offline disaster-preparedness handbook for Japan, built as a PWA. It is meant for the period after a disaster, when the network may be down.

**Built**

- An app that works offline once installed and makes no AI or API calls at runtime.
- Content delivered as versioned packs. The app keeps the last verified pack as a fallback if a newer one is damaged.
- A first set of draft articles written from primary sources, with the sources for each article recorded.

**Verified**

- Installation and offline use on a real iPhone.
- Independent review of the draft articles by several AI models.

**Not yet done**

- Final human approval of the articles. Until then they remain drafts.
- Public release.

## Matrium (planned)

**Status: planned. Nothing is implemented, and the design is not fixed.**

Matrium is a separate project from the Meeting Room. The idea is a personal store of source material that can hand the same selected material to different models. How control over what is handed over, and when, is divided between the human and the models is still an open design question. It is meant to be a shared archive, not a controller of the models.

None of the Meeting Room results above apply to Matrium. The two are not connected today, and the Meeting Room's frozen files and evidence will not be rewritten to make them look connected.

## Research directions

These are plans. No results are claimed here.

- **Multi-agent coordination and comparison**: how several models work together on one task, and how their outputs differ.
- **Context and memory management**: which kinds of context are given to which model, and how changing them changes behavior.
- **Behavioral differences and information handoff**: how models differ in practice, and what is kept or lost when work is handed from one model or session to another.

The per-provider adapters in the Meeting Room were built as groundwork for this.

## Reuse

This repository holds descriptions only. No license is granted for the private source code, and nothing here is a deployment guide.

## Contact

Through this GitHub account: [Nagikolab](https://github.com/Nagikolab)
