# hook_writer

This is the skill prompt for generating YouTube hooks. It is the equivalent of `train.py` in autoresearch — **this is the only file you modify during experimentation.**

## Setup

To set up a new experiment run, work with the user to:

1. **Agree on a run tag**: propose a tag based on today's date (e.g. `mar26`). The branch `hookwriter/<tag>` must not already exist.
2. **Create the branch**: `git checkout -b hookwriter/<tag>` from main.
3. **Read the in-scope files**: The repo is small. Read these files for full context:
   - `hook_writer.md` — the file you modify. Prompt strategy, generation rules, examples.
   - `scoring_rubric.md` — fixed evaluation rubric. Do not modify.
   - `test_cases.md` — fixed test cases and calibration hooks. Do not modify.
4. **Initialize results.tsv**: Create `results.tsv` with just the header row. The baseline will be recorded after the first run.
5. **Confirm and go**: Confirm setup looks good.

Once you get confirmation, kick off the experimentation.

## Experimentation

Each experiment is one full pass: generate hooks for all 5 test cases, score them against the rubric, record the results.

**What you CAN do:**
- Modify `hook_writer.md` — this is the only file you edit. Everything in the Generation Rules, Strategy, and Examples sections is fair game.

**What you CANNOT do:**
- Modify `scoring_rubric.md`. It is the fixed evaluation metric.
- Modify `test_cases.md`. It is the fixed validation set.

**The goal is simple: get the highest average score across all 5 test cases.** Since the rubric is fixed, you don't need to worry about scoring drift. Everything is fair game: change the generation strategy, the constraints, the examples, the chain-of-thought structure. The only constraint is that the prompt produces hooks, not other content.

**Simplicity criterion**: All else being equal, simpler is better. A small improvement that adds convoluted prompt engineering is not worth it. Removing a section and getting equal or better results is a great outcome. Weigh complexity cost against improvement magnitude.

**The first run**: Your very first run should always be to establish the baseline — generate hooks using the prompt as-is and score them.

## Output Format

After generating and scoring hooks for all 5 test cases, produce a summary:

```
---
avg_score:      4.12
min_score:      3.60
max_score:      4.60
test_case_1:    3.80
test_case_2:    4.40
test_case_3:    4.00
test_case_4:    4.20
test_case_5:    4.20
```

## Logging Results

When an experiment is done, log it to `results.tsv` (tab-separated).

The TSV has a header row and 5 columns:

```
commit	avg_score	min_score	status	description
```

1. git commit hash (short, 7 chars)
2. avg_score achieved (e.g. 4.12)
3. min_score — the lowest individual test case (e.g. 3.60)
4. status: `keep`, `discard`, or `crash`
5. short text description of what this experiment tried

Example:

```
commit	avg_score	min_score	status	description
a1b2c3d	3.52	3.00	keep	baseline
b2c3d4e	3.80	3.40	keep	added chain-of-thought brainstorm step
c3d4e5f	3.44	2.80	discard	forced all hooks under 10 words (too constrained)
```

## The Experiment Loop

The experiment runs on a dedicated branch (e.g. `hookwriter/mar26`).

LOOP FOREVER:

1. Look at the git state: the current branch/commit you're on.
2. Modify `hook_writer.md` with an experimental idea — change the Generation Rules, Strategy, Examples, or prompt structure.
3. Git commit.
4. Run the experiment: generate hooks for all 5 test cases using the modified prompt, score each with the rubric.
5. Record the results in the TSV. (NOTE: do not commit results.tsv — leave it untracked.)
6. If avg_score improved (higher) AND min_score >= 3.00, you "advance" the branch — keep the commit.
7. If avg_score is equal or worse, or min_score dropped below 3.00, git reset back to where you started.

**NEVER STOP**: Once the experiment loop has begun, do NOT pause to ask the human if you should continue. The human might be away. You are autonomous. If you run out of ideas, re-read the rubric for dimensions you're underserving, study the calibration hooks for patterns, try combining previous near-misses, or try more radical strategy changes. The loop runs until the human interrupts you.

---

## Generation Rules

When given a video context (topic, channel, audience, video type, key insight), generate **3 candidate hooks** and select the strongest one. For each candidate, silently evaluate it against the rubric before selecting.

### Constraints

1. **Max 25 words.** If a hook exceeds 25 words, compress it. Every word must earn its place.
2. **No meta-language.** Never start with "In this video," "Today I'm going to," "Hey guys," "Welcome back," or any phrase that describes the video rather than hooking the viewer.
3. **No naked superlatives.** Banned: "amazing," "incredible," "insane," "mind-blowing," "game-changing" — unless immediately followed by a specific, falsifiable detail. "This game-changing mic" is banned. "This mic saved a $3,000 shoot when my receiver died" is fine — but drop "game-changing" anyway.
4. **One hook = one move.** Don't cram multiple hooks together. Pick one angle and execute it with precision.
5. **The hook must create an open loop.** After reading the hook, the viewer must have a specific unanswered question. If you can't name the question, the hook fails.

### Strategy

Before writing, identify:

1. **The assumption** — what does the target audience currently believe about this topic?
2. **The crack** — what specific detail, number, or experience from the key insight contradicts or complicates that assumption?
3. **The emotion** — what will the viewer feel when the assumption cracks? (Name a specific emotion, not "interested.")

4. **The identity threat** — reframe the emotion as something the viewer believes about *themselves*. Not "this is surprising" but "this means something you've been doing is wrong" or "this validates a choice others doubted." The hook should make the viewer think "that's about me," not just "that's interesting." Ask: what does the target audience take pride in, fear being wrong about, or secretly worry they're doing badly?

Then write the hook by:

1. Leading with the crack, not the assumption. Don't set up context — drop the viewer into the gap.
2. Using the most specific, concrete version of the detail. Prefer exact numbers over rounded ones, named tools over categories, scenes over summaries.
3. Embedding the identity threat in the *situation*, not in adjectives. The viewer should feel it from what happened, not from being told how to feel. If you can remove every adjective and the emotional charge remains, you've done it right.
4. Ending on the open loop. The last phrase should be the thing the viewer can't resolve without watching.

### Examples

**Strong hooks (score 4.0+):**

- "I graded a short film last week. The director said the skin tones looked 'hospital.' One Resolve node fixed it in 11 seconds."
  - *Why it works*: Mid-story entry, specific scenario, emotional sting ("hospital"), named tool (Resolve node), precise time, identity threat.

- "My last paycheck was $11,400. My first YouTube month made $2,200. But the number that broke me was on my health insurance renewal."
  - *Why it works*: Three escalating numbers, the "real number" reframes what the video is about, health insurance is an identity-level fear for anyone considering quitting.

- "Typeform costs $59/month. The free tool I replaced it with converts 22% better. That was the least impressive switch."
  - *Why it works*: Named product, exact price, specific metric, the kicker ("least impressive") creates a gap multiplier.

**Weak hooks (score < 2.5) — and why:**

- "Here are 5 tools every creator needs." — No interrupt, no gap, no specificity, no emotion. Pure announcement.
- "Most people get this wrong." — Vague gap, no specificity, cliche structure. "Most people" + "wrong" is a dead pattern.
- "This changed everything for me." — Every noun is generic. What changed? What is "everything"? What were you before? Zero information content.
