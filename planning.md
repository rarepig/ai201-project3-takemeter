# Planning: TakeMeter — r/leagueoflegends Post Classifier

## 1. Community

**r/leagueoflegends.** High-volume subreddit where posts clearly differ
in *function* — some inform, some ask, some argue — which makes
classification meaningful. See Section 2 for how the labels were derived.

## 2. Labels

Initial plan borrowed an NBA-style `analysis`/`hot_take`/`reaction`
taxonomy. After reading 30–40 real posts, genuine analysis turned out to
be rare; what's actually common is plain info-sharing and question-asking.
Redesigned the labels to match what posts actually do, not what I assumed.

**`info`** — Primary purpose is relaying a fact/event; little to no
personal evaluation.
- *"Phantasm becomes the first ever player to hit 4000 LP"*
- *"T1 vs. Gen.G ... Post Match Discussion"* (results, bans, stats)

**`question`** — Primary purpose is soliciting the community's opinion or
explanation; author doesn't land on a firm conclusion.
- *"Which player is the best OTP in League?"*
- *"Why aren't there more high elo Katarina players?"* — proposes 3
  hypotheses but explicitly leaves the question open.

**`argument`** — Author takes and defends a clear position, evidence
strong or weak.
- *"Aegis is too unbalanced in favour of non-priority roles"* — claim +
  EUW top-10 role data + proposed fix.
- *"I feel like league is more fun to think about than to play"* — real
  claim, weak/anecdotal support.

**Scope:** Only posts with substantive body text. Clip/video-only posts
(no real text) are excluded — they'd teach the model a title-only
shortcut instead of the content distinction we care about.

## 3. Hard Edge Cases

**1 — Question with a developed hypothesis in the body.** *"Why aren't
there more high elo Katarina players?"* proposes real explanations but
never commits to one. **Rule:** label `argument` only if the author lands
on and defends one conclusion; if hypotheses stay open/unresolved →
`question`.

**2 — Info post with a brief evaluative aside.** *"...truly an insane
achievement"* tacked onto an otherwise factual recap. **Rule:** judge by
the post's primary purpose, not by whether any opinion language appears
anywhere → `info`.

**3 — Rhetorical question (anticipated, not yet observed in samples).**
A title phrased as a question but the body argues a one-sided position
rather than genuinely asking. **Rule:** if removing the question mark
wouldn't change how the body reads, label `argument`, not `question`.

## 4. Data Collection Plan

**Method:** Manual collection — browse r/leagueoflegends directly (hot /
top / search) and copy title + body text by hand into a spreadsheet with
`text`, `label`, `notes` columns. Posts with no real body text
(clip/video-only) are skipped during collection.

Sample across thread types to avoid skew: balance-discussion threads
(`argument`), patch/esports recaps (`info`), "what do you think" threads
(`question`). Target 200+ examples, no label above 70%. If a label is
underrepresented at 200, keep browsing label-specific search terms (e.g.
"unbalanced," "anyone else") until it clears 20% of the total.

**Update after first ~30 examples:** Browsing hot/top alone (no search
terms) produced a strong skew toward `question` — general front-page
threads tend to be casual discussion/questions, while `info` (patch
notes, official recaps) and `argument` (developed, evidence-backed
positions) post less frequently to the front page. Going forward,
collection is split roughly evenly across three passes: (1) hot/top with
no filter, (2) search terms skewing `argument` ("unbalanced," "nerf,"
"should Riot," "overpowered"), (3) search terms skewing `info` ("patch
notes," "PSA," official esports recap threads) — rather than relying on
hot/top to naturally balance itself.

## 5. Evaluation Metrics

- **Per-class precision/recall/F1** — overall accuracy alone can hide a
  model that just predicts the majority label. With three labels of
  uneven size, a model could lean on whichever class turns out most
  common and still post a deceptively high overall accuracy, so per-class
  F1 is needed to confirm it actually learned all three distinctions.
- **Confusion matrix**, read for directional asymmetry — a skewed error
  direction between two classes signals an underspecified boundary in the
  training data. I'll watch the `question` ↔ `argument` cells specifically,
  since that's the boundary Edge Case 1 and 3 are about; if errors cluster
  there, it confirms the taxonomy's hardest distinction is exactly where I
  expected it to be.
- **Baseline vs. fine-tuned on the same test set** — confirms fine-tuning
  actually helped rather than the task being trivial either way.

## 6. Definition of Success

- Fine-tuned accuracy ≥ baseline + **15 points**.
- Every label F1 ≥ **0.65** (not just the majority class).
- Dominant confusion pair, if any, should trace back to a documented edge
  case in Section 3 — if it doesn't, the labels need revision, not just
  more data.
- "Deployment-ready" bar: F1 ≥ 0.75 for all three classes.

## AI Tool Plan

- **Label stress-testing:** Give Claude the label definitions + edge
  cases, ask for 5–10 borderline example posts before annotating 200, to
  catch definition gaps early.
- **Annotation assistance:** May use an LLM to pre-label a batch using
  these exact definitions, then manually review/correct every label
  before it enters the CSV. Will disclose this in the README.
- **Failure analysis:** After fine-tuning, paste misclassified examples
  into Claude to surface candidate patterns, then verify each pattern
  myself against the actual text before writing it up.