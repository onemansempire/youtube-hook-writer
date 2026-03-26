# Test Cases

These are the validation set for the hook writer skill. Each test case defines an input (video context) and calibration hooks at known quality levels. Use these to verify that the skill prompt produces hooks that score at or above the calibration targets, and that the scoring rubric produces consistent scores across runs.

**Do not modify this file during experimentation.** It is the fixed evaluation data.

---

## How to Use

For each test case:

1. Feed the **Input** to the hook writer skill prompt.
2. Score the generated hooks using `scoring_rubric.md`.
3. Compare against the **Calibration Hooks** — the skill should consistently produce hooks scoring >= 3.50/5.00.
4. If generated hooks score below calibration targets across 3+ test cases, the experiment is a regression.

---

## Test Case 1: Tutorial / How-To

**Input:**
```
Topic: Color grading footage in DaVinci Resolve
Channel: Mid-size filmmaking education channel (50K subscribers)
Target audience: Indie filmmakers and video editors, intermediate skill level
Video type: Tutorial
Key insight: Using the qualifier tool to isolate and grade skin tones separately from the environment
```

**Calibration Hooks:**

| Hook | Expected Score | Why |
|------|---------------|-----|
| "Here's how to color grade in DaVinci Resolve." | ~1.40 | No interrupt, no gap, no specificity, flat, functional but generic. |
| "Most people color grade skin tones wrong." | ~2.20 | Mild interrupt ("wrong"), vague gap ("most people"), no concrete detail. |
| "Your actor's face looks green and you don't even see it — here's the one DaVinci tool that fixes it in two clicks." | ~3.80 | Specific problem (green skin), named tool category, concrete promise (two clicks), stakes (your footage looks bad and you're blind to it). |
| "I graded a short film in Resolve last week. The director said the skin tones looked 'hospital.' One qualifier node fixed it in 11 seconds." | ~4.40 | Mid-story opening, specific scenario (short film, director feedback), exact tool (qualifier node), precise time (11 seconds), emotional sting ("hospital"), identity threat (your work might look clinical). |

---

## Test Case 2: Personal Story / Vulnerability

**Input:**
```
Topic: Quitting a six-figure job to do YouTube full-time
Channel: Creator economy / entrepreneurship (120K subscribers)
Target audience: People with day jobs considering content creation full-time
Video type: Personal story with lessons
Key insight: The math doesn't work the way people think — the real cost isn't the salary, it's the optionality you lose
```

**Calibration Hooks:**

| Hook | Expected Score | Why |
|------|---------------|-----|
| "I quit my job to do YouTube full-time and here's what happened." | ~1.60 | Overused format, no interrupt, complete narrative arc already implied. |
| "Quitting my job was the scariest thing I've ever done." | ~2.00 | Mild emotion, but "scariest thing I've ever done" is a cliche. No specificity. No gap. |
| "I make more on YouTube than I did at my job. I'd still tell you not to quit." | ~3.80 | Contradiction creates strong interrupt and gap. Credible because it's against self-interest. Tight. But lacks concrete numbers. |
| "My last paycheck was $11,400. My first full-time YouTube month made $2,200. But the real number that broke me was the one on my health insurance renewal." | ~4.60 | Three specific numbers, escalating tension, the "real number" creates a layered gap, health insurance hits identity (provider, adult responsibility), extremely tight narrative arc in three sentences. |

---

## Test Case 3: Contrarian / Myth-Busting

**Input:**
```
Topic: Why posting daily on YouTube is bad advice
Channel: YouTube strategy / growth (30K subscribers)
Target audience: Small YouTubers trying to grow (under 10K subscribers)
Video type: Contrarian take / analysis
Key insight: YouTube's algorithm rewards session time per video, not upload frequency — daily posting dilutes your average and trains the algorithm to suggest you less
```

**Calibration Hooks:**

| Hook | Expected Score | Why |
|------|---------------|-----|
| "You don't need to post every day on YouTube." | ~1.40 | Statement of opinion, no supporting mechanism, no gap. |
| "Posting daily might be hurting your channel." | ~2.20 | "Might be" hedges. "Hurting" is vague. No mechanism, no proof structure. |
| "I posted daily for 90 days. My channel grew slower than when I posted twice a week. The algorithm literally showed my videos to fewer people." | ~3.80 | Specific timeframe (90 days), concrete comparison (daily vs 2x/week), named mechanism (algorithm reach), personal evidence. Slightly long. |
| "Every video you post teaches YouTube who to show it to. Post a weak video and you just told the algorithm your audience doesn't care. Here's what 90 days of daily posting did to my impressions graph." | ~4.40 | Personifies the algorithm (pattern interrupt), creates mechanism-level understanding, "impressions graph" is a specific artifact that creates visual curiosity, "you just told the algorithm" is identity-level (your actions betrayed you). |

---

## Test Case 4: Product Review / Gear

**Input:**
```
Topic: Reviewing the Rode Wireless Pro microphone system
Channel: Tech/gear review (85K subscribers)
Target audience: YouTubers and podcasters evaluating wireless mic systems
Video type: Review
Key insight: The onboard recording is the killer feature — it saved a $3,000 shoot when the receiver dropped signal for 40 seconds
```

**Calibration Hooks:**

| Hook | Expected Score | Why |
|------|---------------|-----|
| "Today I'm reviewing the Rode Wireless Pro." | ~1.20 | Pure announcement. Zero hook mechanics. |
| "Is the Rode Wireless Pro worth it?" | ~1.80 | Question format implies a gap, but it's the most generic review hook possible. No stakes, no specificity beyond the product name. |
| "My wireless mic dropped signal for 40 seconds during a client shoot. I didn't lose a single word of audio. Here's why." | ~4.00 | Specific failure scenario (40 seconds, client shoot), paradoxical outcome (didn't lose audio), concrete gap (how?), real stakes ($3K shoot). Doesn't name the product — that's the gap. |
| "At 00:47:23 in a $3,000 shoot, my Rode Wireless Pro lost signal. The client was mid-sentence. I didn't know until I got home. Every word was there." | ~4.60 | Exact timestamp, exact dollar amount, mid-action scene, escalating tension (lost signal -> didn't know -> every word was there), the reversal is specific to an observable product feature. Irreducibly tight. |

---

## Test Case 5: Listicle / Resource

**Input:**
```
Topic: 5 free tools that replaced my $500/month software stack
Channel: Productivity / creator tools (40K subscribers)
Target audience: Solopreneurs and freelancers looking to cut costs
Video type: Listicle
Key insight: The fifth tool (Tally for forms) replaced a Typeform subscription and actually converts better because of faster load times
```

**Calibration Hooks:**

| Hook | Expected Score | Why |
|------|---------------|-----|
| "Here are 5 free tools every creator needs." | ~1.40 | Generic listicle opener. "Every creator needs" is an unsupported universal claim. |
| "Stop paying for software you don't need." | ~2.00 | Mild command interrupt, but completely vague. No specificity. What software? How much? |
| "I cancelled $500 a month in subscriptions and my business didn't notice. Five free tools replaced everything." | ~3.60 | Specific amount ($500/mo), surprising claim (business didn't notice), clear gap (which tools?). "Everything" is slightly vague. |
| "Typeform costs me $59 a month. The free tool I replaced it with loads faster and converts 22% better. That was the least impressive switch on this list." | ~4.60 | Named product, exact price, specific metric (22% conversion lift), named mechanism (load speed), the kicker ("least impressive") reframes the whole video as escalating value. Layered gap: if that's the worst one, what are the others? |

---

## Scoring Consistency Check

Run each calibration hook through the scoring rubric. If the rubric-assigned score deviates from the expected score by more than **0.50 points** on more than 2 calibration hooks, the rubric application is miscalibrated — re-read the rubric anchors before continuing.

## Baseline Target

The hook writer skill prompt, in its unmodified baseline form, should produce hooks that score **>= 3.50/5.00** on average across all 5 test cases. This is the baseline. Experiments that consistently score below 3.50 are regressions.
