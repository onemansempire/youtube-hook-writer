# Hook Scoring Rubric

This rubric is the fixed evaluation metric for the hook writer skill. It is the equivalent of `prepare.py` in autoresearch — **do not modify it during experimentation.** All hooks are scored against this rubric so that experiments are directly comparable.

## How to Score

Score each hook on **5 dimensions**, each on a **1–5 scale**. The final score is the unweighted mean of all five dimensions, reported to two decimal places.

Every score band has **observable criteria** — things you can point to in the text. "I feel like it's creative" is not a valid justification. "The hook names a specific number and an unexpected category" is.

---

## Dimension 1: Pattern Interrupt

Does the hook break the viewer's default scrolling behavior? Can you identify a specific textual mechanism that violates expectations?

| Score | Anchor | Observable Criteria |
|-------|--------|-------------------|
| **1** | Generic opener | Opens with a common phrase ("In this video," "Hey guys," "So today"). No element contradicts viewer expectations. |
| **2** | Mild surprise | Contains one unexpected word or claim, but the overall structure is predictable (e.g., "The REAL reason X" where "real" is the only surprise). |
| **3** | Clear disruption | Uses a recognizable interrupt device: a contradictory statement, a taboo-adjacent claim, an absurd juxtaposition, or starts mid-story. The viewer would need to pause to process. |
| **4** | Strong disruption | Combines two or more interrupt devices (e.g., contradiction + specificity, mid-action opening + stakes). The opening line would feel out of place in a normal conversation. |
| **5** | Visceral stop | The hook is structurally anomalous — it violates genre conventions, opens with a sound/image description that demands attention, or makes a claim so precise and counterintuitive that ignoring it feels costly. You can identify the exact words that create the interrupt. |

---

## Dimension 2: Curiosity Gap

Does the hook open a question or tension that the viewer needs the video to resolve? Is the gap specific enough to create real pull, but not so complete that there's nothing left to learn?

| Score | Anchor | Observable Criteria |
|-------|--------|-------------------|
| **1** | No gap | The hook is a complete statement with no unresolved tension. The viewer knows what the video will say. (e.g., "I'm going to show you how to edit videos.") |
| **2** | Vague gap | There is an implied question, but it's generic — the viewer could guess the answer or doesn't care enough. (e.g., "Most people get this wrong.") What is "this"? Why should I care? |
| **3** | Clear gap | The hook creates a specific open question. The viewer can articulate what they don't know. (e.g., "There's a setting in Premiere Pro that cuts render time in half — and it's off by default.") What setting? Where? |
| **4** | Layered gap | The hook opens multiple questions or creates a gap that itself raises a second question. (e.g., "I deleted my best-performing video yesterday. My subscriber count went up.") Why delete it? Why did subs go up? Are those connected? |
| **5** | Compulsive gap | The hook creates a tension so specific and paradoxical that abandoning it feels like an unresolved itch. The gap involves the viewer's identity, a deeply held assumption, or a consequential decision. Closing the tab would feel like a loss. You can name the specific assumption being threatened. |

---

## Dimension 3: Specificity and Credibility

Does the hook use concrete, verifiable details rather than vague claims? Can you point to specific nouns, numbers, names, or scenarios?

| Score | Anchor | Observable Criteria |
|-------|--------|-------------------|
| **1** | Pure abstraction | All nouns are generic ("things," "stuff," "people"). No numbers, names, timeframes, or concrete scenarios. (e.g., "This changed everything for me.") |
| **2** | One concrete detail | Contains a single specific element (a number, a name, a timeframe) but the rest is vague. (e.g., "I tried 5 different methods and one finally worked.") The "5" is specific; "methods" and "worked" are not. |
| **3** | Grounded | At least two concrete, falsifiable details. The viewer could fact-check or visualize the scenario. (e.g., "I spent $400 on a lighting setup, then a cinematographer told me to use a $12 shower curtain.") |
| **4** | Highly specific | The hook names a precise scenario, tool, amount, or outcome that signals insider knowledge. The details are unexpected — not the obvious examples. (e.g., "The YouTube algorithm penalizes videos with over 14% audience drop-off in the first 30 seconds — here's what happens at second 31.") |
| **5** | Irreducibly concrete | Every noun is specific. The hook reads like a micro-story with named actors, exact quantities, and a scene you can picture. Removing any detail would weaken it. (e.g., "Last Tuesday, my 340-subscriber cooking channel got 2.1M views because I misspelled 'carbonara' in the thumbnail.") |

---

## Dimension 4: Emotional Charge

Does the hook carry genuine emotional weight? Can you name the specific emotion it targets and identify the words that carry that charge?

| Score | Anchor | Observable Criteria |
|-------|--------|-------------------|
| **1** | Emotionally flat | The hook reads like a table of contents entry. No words carry affect. The tone is informational and neutral. |
| **2** | Mild affect | One word or phrase gestures toward emotion ("amazing," "crazy," "you won't believe") but it's a cliche intensifier, not a felt experience. Remove it and the sentence barely changes. |
| **3** | Real stakes | The hook establishes something at risk — money, reputation, time, a relationship, a goal. You can name the specific thing at stake and it matters to the target audience. |
| **4** | Felt tension | The hook creates a visceral response: anxiety, outrage, envy, fear of missing out, or vindication. The emotional charge comes from the *situation described*, not from adjectives. You could remove all adjectives and the emotion would remain. |
| **5** | Identity-level charge | The hook threatens or validates something the viewer believes about themselves. The emotion is not just "that's interesting" but "that's about me." You can name the identity or belief being activated. (e.g., a hook that makes a self-taught creator question whether their approach has been sabotaging them.) |

---

## Dimension 5: Economy

Is every word earning its place? Can you identify any words that could be cut without losing meaning or impact?

| Score | Anchor | Observable Criteria |
|-------|--------|-------------------|
| **1** | Bloated | The hook is 30+ words and contains filler phrases ("basically," "literally," "so what happened was"), redundant clauses, or throat-clearing before the actual hook begins. |
| **2** | Loose | The hook could lose 30%+ of its words without losing meaning. There are unnecessary qualifiers, hedges, or setup before the interesting part. |
| **3** | Functional | Most words serve a purpose. One or two could be cut, but nothing egregious. The hook is under 25 words. |
| **4** | Tight | Every word carries meaning or rhythm. The hook is under 20 words. Cutting any word would noticeably weaken it. You can test this by trying to remove each word — none are disposable. |
| **5** | Irreducible | The hook is under 15 words and reads like it was compressed from a longer idea. No word can be removed. The structure itself creates emphasis (through rhythm, line breaks, or parallel construction). It feels crafted, not just short. |

---

## Scoring Output Format

When scoring a hook, produce output in this exact format:

```
HOOK: "<the hook text>"
SCORES:
  pattern_interrupt: <1-5> — <one-sentence justification citing specific words/devices>
  curiosity_gap:     <1-5> — <one-sentence justification naming the open question>
  specificity:       <1-5> — <one-sentence justification listing the concrete details>
  emotional_charge:  <1-5> — <one-sentence justification naming the emotion and its source>
  economy:           <1-5> — <one-sentence justification with word count and any cuttable words>
  TOTAL: <mean to 2 decimal places>/5.00
```

Every justification must reference **observable features of the text**. If you cannot point to specific words or structures to justify a score, lower it.
