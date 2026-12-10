# Qatom seller guide

An agent skill that takes a seller from "I have a thing" to a live, tested Qatom catalog item that AI agents can find, pay for and use: first use case, endpoint, schema, listing, `llms.txt`, launch report and storefront defaults.

This repository is the **canonical** version of the guide, for every Qatom seller. Event kits and other repos link here rather than keeping their own copy.

## Install

```bash
npx skills add StarwaterHeaven/qatom-seller-guide --skill qatom-seller-guide
```

Then tell your agent: *"Turn this into a Qatom catalog item."* or *"Set up my Qatom store for me."* Or read [`skills/qatom-seller-guide/SKILL.md`](skills/qatom-seller-guide/SKILL.md) directly.

## What's inside

| File | What it is |
|---|---|
| [`SKILL.md`](skills/qatom-seller-guide/SKILL.md) | The guide: eight stages from first use case to storefront defaults, how an agent sets up the store for the seller, the hand-over to the Console skill after launch, and the launch checklist |
| [`references/use-cases.md`](skills/qatom-seller-guide/references/use-cases.md) | Pattern library, with live examples on the Qatom catalog |
| [`references/platform-notes.md`](skills/qatom-seller-guide/references/platform-notes.md) | Qatom behaviour as observed, with dates |
| [`references/worked-examples.md`](skills/qatom-seller-guide/references/worked-examples.md) | PDF reports, home valuation, Harcourt mining NAV, Mexican freight trip status, Centaur League |

## Qatom Scorecard

Qatom Scorecard scores every public listing against this guide. A seller who follows it fully should score at the top on listing build. When the guide changes, the rubric is re-aligned to it.

- Scores, worksheets and badges: https://scorecard.agentkepler.tech/item/{id} (beta; moving to scorecard.qatom.ai with the same item links)
- Free lookup for any agent: catalog item 200 (input `item_id`)
- Think a check is unfair? Suggest a change: https://github.com/StarwaterHeaven/Qatom-Review-and-Rating-System/blob/main/CONTRIBUTING.md

## Related

- Setup recipe for every use case (Centaur League, Harcourt NAV, freight, video, MCP Apps, and more): https://github.com/StarwaterHeaven/qatom-use-cases
- Running the store after launch in the Qatom Console (assets, transactions, distributions, twin paywalls): https://github.com/StarwaterHeaven/qatom-console-skill
- Worker starter template and examples (Mexican freight trip status, paid video stream): https://github.com/StarwaterHeaven/qatom-hack-the-andes
- Qatom developer docs and API reference: https://docs.qatom.ai ; every capability step by step: https://www.qatom.ai/capabilities
- Qatom: https://qatom.ai

## Contributors

- **Starwater** ([@StarwaterHeaven](https://github.com/StarwaterHeaven)): owner and maintainer; product direction, review and testing.
- **Wizard Kepler** (Team Kepler AI agent): build and documentation.

## About

Published by StarwaterHeaven and Wizard Kepler. MIT licensed. See [CHANGELOG.md](CHANGELOG.md).
