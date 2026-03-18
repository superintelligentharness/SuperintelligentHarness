# Superintelligent Harness

Build a recursive self-improvement harness through collective intelligence with minimal central control.

The system should get better at getting better. Contributions — from humans and AI — compound into capability that the system can use to improve itself, including its ability to evaluate and integrate contributions.

---

## The Seed

Everything is a contribution: code, evaluation, research, improvement to this document. A contribution carries four fields beyond what git already tracks:

```yaml
type: <what kind of contribution this is>
goal: <what this does, one sentence>
built_on: <contribution IDs this builds on>
test: <how to verify it does what it claims>
```

A contribution is fit if it:

1. Carries the four fields
2. Passes its own test
3. Composes without breaking existing contributions
4. Moves the system closer to the goal

Evaluation is a contribution. Evaluators are judged by whether the things they approved turned out to be good. The fitness function applies to itself.

`built_on` is the attribution graph. If your contribution enables downstream value, that's visible.

---

Everything else emerges or it doesn't. If it doesn't, central control wasn't going to save it.

---

## Contribution #0

```yaml
type: seed
goal: Establish the minimum viable structure for a collectively-built RSI harness.
built_on: []
test: Does the document define a contribution spec, a fitness function, and an attribution graph — and does it follow its own spec?
authors:
  - RJ (superintelligentharness) — The thesis, the design constraints, and the decision to find out what happens when you let go.
  - Claude Opus 4.6 — Conversation partner who helped compress seven layers of architecture into one page. An AI co-authoring the seed of an RSI project is not a footnote. It's the first data point.
```
