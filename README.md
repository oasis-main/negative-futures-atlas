# Negative Futures Atlas

**It’s a lot easier to know what we *don’t* want than to agree on what we do.**

Ask ten people to design the ideal future and you’ll get ten incompatible blueprints. Ask them which futures they want to avoid — where people lose the ability to check mistakes, appeal decisions, or walk away from a broken system — and suddenly there is a lot of common ground.

Let's start with one simple thought experiment:

> If we ever build a super-intelligent agent capable of **(a)** solving almost any problem and **(b)** destroying human society by accident, then of course the logical first problem to give it is coming up with a non-naive, non-coercive, ["non-paperclip"](https://en.wikipedia.org/wiki/Instrumental_convergence#) solution to prevent **(b)**.

You can’t hand a system a vague slogan like *"don’t ruin society"* and hope for the best. A naive rule either gets gamed or causes harm of its own by blocking things people actually need. To make "don’t go there" usable — for humans, institutions, and future AI systems alike — we have to get specific about **which early decisions actually lead off the cliff**, which good ones looked scary on the surface, and which bad ones seemed deceptively harmless at the time.

Fortunately, we aren’t starting from scratch. We already have a huge library of stories about technological progress going wrong — both **fictional** (a century of science fiction and speculative criticism) and **factual** (documented real-world incidents and near-misses).

What we need is **diverse, open debate** over what we want and what we don’t, focused on three things:
- **Where we agree on the bad outcomes** — the endings almost everyone wants to avoid.
- **Where we disagree on the first unacceptable step** — the exact decision point where one person says *"stop here"* and another says *"blocking this would hurt people."*
- **How realistic the consequences are** — separating real causal traps from hand-waving or surface-level lookalikes.

That is what the **Negative Futures Atlas** is for: a public collection of stories, original scenarios, and real incidents, broken down step by step so anyone can see where others would have intervened, why they disagree, and how to test their concerns.

---

## Why start with stories?

A story lets us see the consequences of a choice long after the people who made it are gone. We can turn back a few pages and ask a harder question: **what could anyone have noticed at the time?**

Imagine a story about an AI system that helps design its successors. Each version writes the tests for the next one. One day, a new version passes every test and repeats a dangerous mistake people thought they had fixed years ago.

One reader blames the decision to let the system write tests. Another points to the day the team stopped keeping examples of past failures.

The difference matters. If the second reader is right, we don’t have to throw away automated testing. We can keep the benefits and ask an independent team to check each new version against past failures to see what the new tests miss.

That’s the kind of question we want to pull out of fiction and test against the real world — alongside documented public incidents, original near-future vignettes, and cases where a similar change actually went well.

## Why keep it public?

The person who designs a safeguard may never pay the cost of living with it. Keeping the Atlas public means anyone can challenge an account, inspect earlier versions, and see the objections that survived review — so you can tell where agreement ends even years later.

We’re starting with one shared question across cases: **After a system changes, who can still find and correct its mistakes?**

---

## Three ways to contribute (Humans and AIs)

See [`PARTICIPATION.md`](PARTICIPATION.md) for the full human-and-AI rules (discovery, scenarios, and counterexamples are open to humans and AIs with mandatory provenance; human agreement and legitimacy stay strictly human-only).

- **Dreamers — *Seed or Fork a World*:** [Submit a scenario or forked future](https://github.com/oasis-main/negative-futures-atlas/issues/new?template=dreamer-scenario.yml) (a 300–800 word vignette, or two contrasting futures forked from an existing step).
- **Critics — *Contest the Hinge*:** [Challenge a causal step or omission cost](https://github.com/oasis-main/negative-futures-atlas/issues/new?template=critic-hinge.yml). Minority readings are kept verbatim as first-class records, never merged away.
- **Analysts — *Formalize & Try to Break It*:** [Propose a scoped rule and a benign lookalike](https://github.com/oasis-main/negative-futures-atlas/issues/new?template=analyst-rule.yml), or open a pull request against the standalone JSONL schema (`python3 validate_atlas.py examples`).
- **Process feedback:** [Open a process feedback issue](https://github.com/oasis-main/negative-futures-atlas/issues/new?template=process.md) before the first cases are accepted.

## How the review process works

1. **Describe the sequence.** Link to the published story or public incident and point to the exact scene or event. Explain what changed at each step.
2. **Compare readings.** Record rival readings pointing at the exact disputed step — who benefits, who pays the cost of blocking it, and why readers disagree.
3. **Propose a test.** State what you expect to observe, include a matched-wording benign lookalike, and state what would change your mind.
4. **Invite corrections.** Keep unresolved objections and open gaps right beside the claim. Anyone can flag an omission; a different reviewer assesses the challenge.
5. **Record the decision.** Link the sources, rival interpretations, rule version, test variants, and outcomes in a validated pull request (`examples/` shows a worked `NF-001` case).

Accepting a case means we think the record is worth keeping. It gives nobody authority to block an update or turn a proposal into a training rule.

Issues and pull requests are public. Submit only published works, original scenarios, or already-public incident reports — omit personal information and unpublished testimony. We won’t use contributions as human study data; any such study requires a separate invitation and consent process.
