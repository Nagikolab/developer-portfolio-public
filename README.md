# Nagikolab — Developer Portfolio

[日本語版はこちら (README.ja.md)](README.ja.md)

I am an independent developer building multi-AI tools, working mainly from an iPhone.

This page describes projects that are still in progress. Their source repositories are private at this stage, so this repository contains descriptions only: no source code, commit history, or internal documents.

For each project I separate three things:

- **Built**: the component exists.
- **Verified**: I have checked it, and I say how.
- **Not yet done**: planned or still open.

## Multi-AI Meeting Room

**Status: in development and verification. Not publicly released.**

A personal environment designed so that models from several providers can take part in the same meeting. The same setup is also meant to serve as a test bench for comparing how the models behave under the same conditions.

**Built**

- A PWA served by a Cloudflare Worker, developed and used mainly on an iPhone.
- A meeting interface with several AI seats, with export and import of meeting logs.
- A separate adapter for each provider: OpenAI, Anthropic, Google, and xAI.
- Guards on live API calls. Live calls are off by default and sit behind per-provider switches, with in-app limits on call count and estimated cost. These guards are meant to lower the chance of unintended spending. They are not a guarantee.

**Verified**

- Operation checked on a real iPhone.
- The Google and xAI adapters each passed a live API test on their own.
- The Meeting Room build that includes both adapters passed its offline test suite.
- One paid end-to-end request per provider was run through that build and completed. The evidence for the Google request has been formally accepted. The evidence for the xAI request has not been formally accepted yet.

**Not yet done**

- A meeting in which live models from several providers all take part in the same session. The seats and the adapters exist, but this has not been verified yet.
- Formal acceptance of the xAI evidence and the closing review of the Google and xAI integration. Until they are finished, that build is not opened for regular use.
- Any public release.

### xAI (Grok) adapter

This is the most recent adapter, and the one built most strictly.

1. **Design.** A written design check came before any code. It fixed the endpoint, the model, and the limits, and a different model audited it.
2. **Implementation.** The adapter has its own transport for the xAI API and does not reuse another provider's transport code. It was built and tested offline first.
3. **Audit.** A model that did not write the code audited the implementation. Adversarial reviews followed, each on a set topic such as provenance or mismatches between the written contract and the code. Findings were fixed or recorded as open.
4. **Live API.** A first live test passed. Later, one paid end-to-end request through the Meeting Room integration was run and completed. Its evidence has not been formally accepted yet.

Still open: archiving the evidence of that request, the acceptance review, and formal closure.

### How it is built

Different AI models hold separate roles in the development process: writing specifications, implementing, and auditing. I act as chair and do the final checks on a real device.

- A change is accepted only after a model that did not write it has audited it and its automated tests pass.
- Accepted files are frozen and their SHA-256 hashes are recorded. Comparing hashes shows whether a frozen file has changed. It detects changes; it does not prevent them.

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

## Research directions

These are plans. No results are claimed here.

- **Multi-agent coordination and comparison**: how several models work together on one task, and how their outputs differ.
- **Context and memory management**: which kinds of context are given to which model, and how changing them changes behavior.
- **Behavioral differences and information handoff**: how models differ in practice, and what is kept or lost when work is handed from one model or session to another.

The per-provider adapters in the Meeting Room were built as groundwork for this.

## Contact

Through this GitHub account: [Nagikolab](https://github.com/Nagikolab)
