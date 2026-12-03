# Rollup: LinkedIn drafts

**Status: Drafted, unposted.** Both are for Shane to edit in his own voice before anything goes out. Each one rests on
one recorded decision in `docs/DECISIONS.md`. Facts come from the repo as read on 3 Dec 2026 (`main` at `1b8ecd6`).
Rollup is a sample build on synthetic data, not deployed, with no users; both drafts say so and claim no results.

Bracketed notes are for Shane to fill with a true detail or cut. No anecdote from his past work was invented.

Rules these drafts follow:
- no founder-journey framing;
- no metrics invented about Rollup (neither draft quotes an eval score, because the recorded-draft scores measure
  the pipeline, not a model, and are easy to misread out of context);
- the background lines used are only the two approved ones;
- no former employer is named.

---

## Draft 1: the retry loop I chose not to build (built on D-31)

**Status: Drafted, unposted.**

> The easiest way to make an AI query tool look smarter is also the easiest way to make it less safe.
>
> I built a sample text-to-SQL tool for marketing-ops questions (Rollup: synthetic data, a made-up B2B company, not
> live). You ask "what did each channel spend?", a model drafts the SQL, and checks written in code decide whether it
> runs. Only one read-only query, only the approved report tables.
>
> When a check says no, the obvious move is to hand the model the error and let it try again. It would lift the
> score.
>
> I didn't. A refusal is final, and the person sees which check said no and why. That's decision D-31 in the
> project's log.
>
> The reason: a loop that retries until the checks pass also teaches whoever is typing exactly what the checks look
> for. Every rejected attempt becomes a hint.
>
> I governed a $100M+ marketing budget through a three-person governance model, so approval controls are familiar
> ground. [Shane: add one true sentence from that work, or cut this line.]
>
> A control you can keep resubmitting against until it gives way isn't a control.
>
> The log also says when to revisit it: once there's live data on what a retry would actually buy.
>
> Where have you seen "just try again" quietly turn a control into a suggestion?
>
> #marketingoperations #ai #governance #martech

---

## Draft 2: safe isn't the same as right (built on D-34)

**Status: Drafted, unposted.**

> I fed my AI query tool a wrong answer on purpose. Every safety check passed it.
>
> The tool is Rollup, a sample build I made with Claude Code on synthetic marketing data (not live). Ask it a
> question, and a model drafts SQL against a small set of approved report tables. Code checks the SQL before it runs, and code checks the answer
> paragraph: every number in it has to be in the query's result (or restate the question).
>
> Among the deliberately bad test drafts was a confident answer to "what is our customer churn rate?" There is no churn
> data. The draft answered anyway, with numbers that really were in its result. Every check passed, because the checks
> prove the answer matches the query. They can't prove the query matches the question.
>
> What caught it was the test set, not the checks. Next to 40 answerable questions, the eval keeps a separate set the
> data can't answer, and one of those passes only if no number is shown (decision D-34). The churn answer showed
> numbers, so it's scored as a miss, and the UI flags it as a known miss instead of letting a clean-looking answer
> pass as a right one.
>
> I led a remote, global team of 26 across four disciplines. [Shane: add one true sentence from that work about
> checking the question behind a report, or cut this line.]
>
> The fix I've written down next is a scope check before the model is ever asked. It isn't built yet.
>
> How do you tell "the numbers tie out" apart from "we answered the right question"?
>
> #marketingoperations #ai #analytics #dataquality

---

Before posting, read each one out loud. Check that every claim about Rollup matches `README.md` and
`docs/DECISIONS.md`. The code and the decisions log are public: github.com/shanelabountyai/rollup
