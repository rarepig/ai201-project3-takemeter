# TakeMeter — r/leagueoflegends Post Classifier

A fine-tuned text classifier that sorts r/leagueoflegends posts by their
communicative **function**: are they sharing information, asking the
community something, or arguing a position? This repo contains the labeled
dataset, the fine-tuning + baseline pipeline, and an honest evaluation of
where the model works and where it breaks.

---

## Community

**r/leagueoflegends.** I chose this community because it is high-volume
(dozens of new text posts a day, so collecting 200+ is easy) and because
its posts differ clearly in *function*. Scrolling the front page you see
patch-note recaps and roster announcements sitting next to "what champ
should I main?" questions sitting next to balance rants — three genuinely
different kinds of writing. That functional variety is what makes the
classification task meaningful rather than arbitrary.

My initial plan borrowed the r/nba-style `analysis` / `hot_take` /
`reaction` taxonomy from the project page. After reading 30–40 real posts,
that framing didn't survive contact with the data: structured "analysis"
posts were rare, and the dominant post types were plain information-sharing
and question-asking. I redesigned the labels to match what the subreddit
actually does.

## Label Taxonomy

**`info`** — The post's primary purpose is relaying a fact or event, with
little to no personal evaluation from the author.
- *"Phantasm becomes the first ever player to hit 4000 LP. In patch 26.6 Riot changed how the LP system worked... he has a 64% winrate on Akshan over 486 games."*
- *"[OFFICIAL] Support Ceos has been allowed to explore his options as announced by Shopify Rebellion."*

**`question`** — The post's primary purpose is soliciting the community's
opinions, experiences, or explanations. The author may offer tentative
guesses but does not land on a firm conclusion of their own.
- *"Which player is the best OTP in League? I'd like to know about your personal picks."*
- *"Can any champ essentially be a tank if they built all tank items? I don't think I know enough about non-tank champs to figure it out myself."*

**`argument`** — The author takes and defends a clear position or makes a
proposal, whether the supporting evidence is strong or weak.
- *"Aegis is too unbalanced in favour of non-priority roles. In the top 10 EUW there are 8 midlaners... my preferred solution is to remove this system."*
- *"I don't understand the mentality of picking Ezreal because he is 'safe'... just play a mage at that point."*

These three are mutually exclusive in practice (a post is fundamentally
*telling*, *asking*, or *arguing*) and cover well over 90% of substantive
text posts without an "other" bucket.

## Data Collection & Labeling

**Source.** Public posts from r/leagueoflegends, collected manually by
browsing the subreddit (hot / top / search). Reddit's official API now
requires pre-approval under its 2025 Responsible Builder Policy, so manual
collection was the practical route. Posts with no substantive body text
(clip- or image-only posts) were excluded at collection time, since a
text classifier would otherwise be forced to learn from titles alone.

**Sampling.** Browsing the front page alone skewed heavily toward
`question`, so I deliberately supplemented with search terms biased toward
the rarer classes — "unbalanced," "nerf," "should Riot" for `argument`;
"patch notes," "PSA," and official esports recap threads for `info` — to
keep the dataset balanced.

**Labeling process.** 220 posts were labeled using the definitions above.
I used an LLM (Claude) to pre-label the full set against the exact label
definitions, then reviewed every label against the post text and corrected
disagreements before finalizing (see AI Usage). The dataset is a single
CSV with `text` (title + body), `label`, and `notes` columns; the notebook
performs the 70/15/15 train/validation/test split automatically.

**Label distribution (220 examples):**

| Label | Count | Share |
|---|---|---|
| argument | 89 | 40.5% |
| question | 77 | 35.0% |
| info | 54 | 24.5% |

No label exceeds 70%, and all three clear 20%.

**Three genuinely difficult examples:**

1. **Rhetorical question — "Someone please explain to me where the Riven
   and Katarina nerfs are?"** Phrased as a question, but the body is a
   one-sided complaint ("are they actually just that out of touch with
   their game?"). **Decision:** `argument` — removing the question mark
   doesn't change how the body reads, so it's arguing, not asking.

2. **Narration ending in a question — "Tied for Most Damage Done"** and
   the Yuumi/Google-doc story post. Long anecdote followed by "Has this
   happened to anyone else?" **Decision:** `question` — the post's
   payoff is soliciting others' experiences, not reporting a fact or
   defending a claim.

3. **Proposal ending in "Thoughts?" — "Now that roles are hard locked in
   champ select, should role-specific balancing be considered?"** The
   body lays out a concrete proposal (role-specific item tuning) before
   closing with "Thoughts?". **Decision:** `argument` — the author has
   already committed to and defended a position; "Thoughts?" is a
   discussion prompt, not genuine uncertainty.

## Fine-Tuning Approach

- **Base model:** `distilbert-base-uncased`
- **Platform:** Google Colab (free T4 GPU)
- **Training:** classification head on top of DistilBERT; 70/15/15
  stratified split; max sequence length 256.

**Key hyperparameter decision — number of epochs (3 → 10).** With the
notebook's default 3 epochs, validation accuracy stalled at 0.52 while
both training and validation loss were still falling — a clear sign of
underfitting, not overfitting. I raised `num_train_epochs` to 10.
Validation accuracy then climbed to ~0.88 and both losses kept decreasing
together (training loss 1.06 → 0.26, validation loss 1.05 → 0.38) with no
upward turn in validation loss, so there was no overfitting signal.
`load_best_model_at_end=True` selects the best checkpoint regardless.
Learning rate (2e-5) and batch size (16) were left at defaults.

## Baseline

The baseline is a **zero-shot prompt to Groq's `llama-3.3-70b-versatile`**,
run on the same locked test set as the fine-tuned model. The system prompt
names the community and task, defines each label in the same words as the
taxonomy above, gives one real example post per label, states the three
edge-case decision rules, and instructs the model to output only the label
name. All 33 test responses parsed cleanly (0 unparseable).

## Evaluation Report

### Overall accuracy

| Model | Accuracy |
|---|---|
| Zero-shot baseline (Groq llama-3.3-70b) | **0.848** |
| Fine-tuned DistilBERT | **0.667** |

Fine-tuning **regressed** by 0.182 against the baseline.

### Per-class metrics

**Baseline (Groq):**

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| info | 1.00 | 0.62 | 0.77 | 8 |
| question | 0.92 | 0.92 | 0.92 | 12 |
| argument | 0.75 | 0.92 | 0.83 | 13 |

**Fine-tuned DistilBERT:**

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| info | 1.00 | 0.25 | 0.40 | 8 |
| question | 0.89 | 0.67 | 0.76 | 12 |
| argument | 0.55 | 0.92 | 0.69 | 13 |

### Confusion matrix (fine-tuned model, test set)

Rows = true label, columns = predicted label.

| true \ pred | info | question | argument |
|---|---|---|---|
| **info** | 2 | 0 | 6 |
| **question** | 0 | 8 | 4 |
| **argument** | 0 | 1 | 12 |

The errors are strongly **directional**: 10 of 11 errors are some other
class being predicted as `argument` (info→argument 6, question→argument
4), while only 1 error goes the other way. The model learned to default
to `argument` whenever unsure.

### Three analyzed errors

1. **"RohanGod receives Worlds 2012 Riven skin..."** — True `info`,
   predicted `argument` (conf 0.66). A factual award report, but it quotes
   the player's emotional tweet ("I AM GENUINELY GRATEFUL..."). The
   evaluative-sounding quoted language pulled the model toward `argument`.
   This is exactly the **Edge Case 2** failure (info post with evaluative
   language) — the model couldn't tell that the *author* isn't the one
   taking a position.

2. **"26.13 Patch Preview"** — True `info`, predicted `argument` (conf
   0.44, its lowest-confidence error). A patch-note dump full of nerf/buff
   vocabulary. Because `argument` posts about balance share that exact
   vocabulary ("nerf," "buff," champion names), the lexical overlap gave
   the model no clean signal to separate a neutral patch recap from a
   balance complaint.

3. **"Someone please explain to me where the Riven and Katarina nerfs
   are?"** — True `argument`, predicted `question` (conf 0.67). This is
   the one error in the *opposite* direction, and it's the hardest case in
   the taxonomy: a rhetorical question (Edge Case 3). The surface form is
   interrogative, so the model read it as asking rather than arguing —
   the reverse of the mistake a human annotator using the decision rule
   would make.

### Sample classifications (fine-tuned model)

Three correctly predicted test-set posts, one per class:

| Post (truncated) | True / Predicted | Confidence |
|---|---|---|
| *"Riot partner trolls ranked games for donations — there is a streamer and Riot partner that trolls Ranked games for donations on stream..."* | info / info | 0.66 |
| *"Emerald/Plat since Season 2, peaked D3 a couple times — is Master actually realistic at this point?..."* | question / question | 0.49 |
| *"G2 are not better than TES. G2 vs TES is basically a guaranteed matchup in the first round..."* | argument / argument | 0.64 |

**Explaining a correct prediction:** The `argument` example *"G2 are not
better than TES"* was classified correctly (0.64). The title itself states
a flat position, and the body defends it point by point against
counterarguments ("TES are international chokers — yet TES stomped G2 at
Worlds"). This is a textbook `argument`: a claim plus a defense, with no
question being asked and no neutral reporting. Note also that the
`question` example sits at only 0.49 confidence — even when the model is
right, it is far less certain on `question`/`argument` boundary cases than
on a clear claim, which is consistent with the confusion-matrix finding
that those boundaries are where the model is weakest.

## Reflection: what the model learned vs. what I intended

I intended the model to learn a **speech-act distinction** — is the author
*informing*, *asking*, or *arguing*? What it actually learned was closer to
a **topic-and-vocabulary heuristic** that collapses toward the majority
class. The clearest evidence is the info→argument failure: `info` and
`argument` posts about esports and patches share almost identical
vocabulary (champion names, "nerf," "Riot," player names), and the true
distinction between them is not lexical but pragmatic — who is taking the
position. With only ~38 `info` training examples, DistilBERT never learned
that pragmatic boundary, and fell back on predicting `argument`, the
largest class (40.5%), whenever the vocabulary was ambiguous. This is the
"directional error = underspecified boundary" pattern: the model
distinguishes `question` reasonably well (its interrogative surface
features are easy to detect) but never learned where `info` ends and
`argument` begins.

This also explains why the baseline beat the fine-tuned model. A large
instruction-tuned LLM already understands the pragmatic notion of "is the
author asserting a position," so it handles the info/argument boundary
zero-shot. Fine-tuning a small model on 154 training examples couldn't
teach that same distinction from scratch — the task turned out to be one
where prompting a capable model is genuinely the better tool, which is an
honest and useful finding rather than a failure of the pipeline.

## Spec Reflection

**One way the spec helped:** The spec's insistence on designing the label
taxonomy *before* collecting data — and its warning not to "design labels
from memory" — directly caused the most important course-correction in the
project. Reading real posts before committing made me throw out the
borrowed `analysis/hot_take/reaction` taxonomy and replace it with
`info/question/argument`, which actually fit the community.

**One way the implementation diverged:** The spec's recommended/illustrated
data path assumed API-style or straightforward scraping access to the
community. Reddit's 2025 Responsible Builder Policy closed off new API
access, so I diverged to fully manual collection. This kept me closer to
the data (I read every post as I collected it) but capped the dataset size
at a hand-collected 220, which is part of why the small fine-tuned model
had limited room to learn the hardest boundary.

## AI Usage

1. **Annotation assistance (disclosed).** I used Claude to pre-label all
   220 posts against the exact label definitions in `planning.md`, then
   reviewed every pre-assigned label against the post text and overrode
   the ones I disagreed with — particularly the borderline cases
   (rhetorical questions, narration-plus-question, proposal-plus-"Thoughts?")
   documented in the difficult-examples section. The model did not get the
   final say on any label; it produced a first pass that I corrected.

2. **Failure pattern analysis.** I gave the list of misclassified test
   examples to Claude and asked it to identify common themes. It surfaced
   the info→argument directional pattern and the shared-vocabulary
   hypothesis; I then verified that pattern myself by re-reading the
   misclassified posts and checking it against the confusion matrix before
   writing the error analysis above. I discarded framings that the actual
   examples didn't support and kept only what the data confirmed.

## Files

- `planning.md` — design notes written before data collection
- `takemeter_dataset.csv` — 220 labeled examples (`text`, `label`, `notes`)
- `confusion_matrix.png` — fine-tuned model confusion matrix
- `evaluation_results.json` — metrics summary from the notebook
- `README.md` — this file