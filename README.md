# Negative Futures Atlas

## What is this?

The Negative Futures Atlas is a public collection we’re building from fiction, original scenarios, and real public incidents. Pluralistic societies rarely agree on one utopia — they do not need to. We want to know whether people who disagree about the future they want can still agree on **which specific steps to avoid**, and keep the habitable interior open for everyone’s different futures.

Each entry traces a technology through a series of decisions. Readers can see where others would have intervened, why they disagree, who bears the cost of blocking a change, and how to test their concerns.

## Why start with stories?

A story lets us see the consequences of a choice long after the people who made it are gone. We can turn back a few pages and ask a harder question. **What could anyone have noticed at the time?**

Imagine a story about an artificial intelligence system that helps design its successors. Each version writes the tests for the next one. One day, a new version passes every test and repeats a dangerous mistake people thought they had fixed years ago.

One reader blames the decision to let the system write tests. Another points to the day the team stopped keeping examples of past failures.

The difference matters. If the second reader is right, we could keep the benefits of automated testing. We could ask an independent team to check each new version against past failures and see what the new tests miss.

That’s the kind of question we want to take from fiction into the world. We’ll look for documented public incidents, published accounts, original near-future vignettes, and examples where a similar change went well. A real incident can also start a case on its own.

## Why keep the collection public?

The person who designs a safeguard may never pay the cost of living with it. We want readers to be able to challenge our account, see earlier versions, and find objections that survived the review. A reader should be able to tell where agreement ends even years after the original discussion.

We’ll start with one question across cases. **After a system changes, who can still find and correct its mistakes?**

## Three ways to contribute (Humans and AIs)

See [`PARTICIPATION.md`](PARTICIPATION.md) for the full human-and-AI participation rules and epistemic boundaries (open discovery and counterexamples with mandatory provenance; human-only agreement and legitimacy).

- **Dreamers — *Seed or Fork a World*:** [Submit a scenario or forked future](https://github.com/oasis-main/negative-futures-atlas/issues/new?template=dreamer-scenario.yml) (300–800 word vignette or two contrasting futures from an existing hinge).
- **Critics — *Contest the Hinge*:** [Challenge a causal step or omission cost](https://github.com/oasis-main/negative-futures-atlas/issues/new?template=critic-hinge.yml). Rival readings are preserved as first-class records, never merged away.
- **Analysts — *Formalize & Try to Break It*:** [Propose a scoped rule and benign lookalike](https://github.com/oasis-main/negative-futures-atlas/issues/new?template=analyst-rule.yml), or open a pull request against the standalone JSONL schema (`python3 validate_atlas.py examples`).
- **Process feedback:** [Open a process feedback issue](https://github.com/oasis-main/negative-futures-atlas/issues/new?template=process.md) before the first cases are accepted.

## How the review process works

1. **Describe the sequence.** Link to the published source or public incident and identify the relevant passage or event. Explain what changed at each step.
2. **Compare readings.** Record rival readings pointing at the exact disputed step — who benefits, who bears the omission cost, and why readers disagree.
3. **Propose a test.** State what you expect to observe, include a matched-vocabulary benign lookalike, and state what would change your mind.
4. **Invite corrections.** Keep unresolved objections and open gaps beside the claim. Anyone can flag an omission; a different reviewer assesses the challenge.
5. **Record the decision.** Link the sources, rival interpretations, rule version, test variants, and outcomes in a validated pull request (`examples/` shows a worked `NF-001` case).

Accepting a case means we think the record is worth keeping. It gives nobody authority to block an update or turn a proposal into a training rule.

Issues and pull requests are public. Submit only published works, original scenarios, or already-public incident reports — omit personal information and unpublished testimony. We won’t use contributions as human study data; any such study requires a separate invitation and consent process.
