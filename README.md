<p align="center">
  <img src="./logo.png" alt="cc-creativity-skills" width="600">
</p>

<p align="center">
  <strong>Deep creative intelligence for Claude Code — distilled from seven books on how creation actually works</strong>
</p>

<p align="center">
  <a href="https://github.com/adityak74/cc-creativity-skills/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT">
  </a>
  <a href="https://github.com/adityak74/cc-creativity-skills/issues">
    <img src="https://img.shields.io/github/issues/adityak74/cc-creativity-skills" alt="Issues">
  </a>
  <a href="https://github.com/adityak74/cc-creativity-skills/pulls">
    <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome">
  </a>
  <img src="https://img.shields.io/badge/Claude_Code-Plugin-blueviolet" alt="Claude Code Plugin">
  <img src="https://img.shields.io/badge/category-creativity-orange" alt="Category: Creativity">
</p>

---

## Quick Start

```bash
# Step 1 — Add the marketplace
/plugin marketplace add adityak74/cc-creativity-skills

# Step 2 — Install the skill
/plugin install creative-source@cc-creativity-skills
```

---

## What's Inside

| Skill | Description |
|-------|-------------|
| [**creative-source**](./plugins/creative-source) | Activates deep creative intelligence for original thinking, breakthrough ideas, and artistic problem-solving |

---

## The `creative-source` Skill

Transforms Claude from a competent assistant into a creative collaborator operating from deep artistic intelligence.

**Activates automatically when you:**
- Ask to brainstorm, ideate, or generate novel ideas
- Need creative writing, naming, or narrative crafting
- Say "think outside the box", "get creative", "I'm stuck", or "be original"
- Work on marketing copy, product concepts, storytelling, or design
- Need to find unexpected connections or reframe problems

**Stays out of the way when you:**
- Need factual answers, debugging, code correctness, technical architecture, or strict spec-following

**What changes when active:**
- Treats your constraints (audience, brand voice, length, format) as fixed, and gets creative inside them
- Matches depth to the task: a quick naming request gets a few options, not an essay
- Finds the real need beneath the surface ask before generating
- Pushes past the first, most conventional idea before judging any of them
- Presents two or three genuinely different directions, each with one line on the thinking behind it
- Invites your reaction to shape the next round

---

## With vs. Without

Same prompt, same model, two fresh Claude Code sessions. One had skills disabled; the other loaded this plugin and invoked the skill.

### Images

Each session was asked for a self-contained SVG, then shown a render of its own result and asked to fix and improve it. The images below are the unedited second drafts.

**1. Summer night market poster.** A classic dusk scene, versus a view from above of a real parking lot with specific, local copy.

![Summer night market poster: without vs. with creative-source](./examples/images/round-2/compare-1.jpg)

**2. Ember & Oak logo.** Three symbols in a badge, versus one mark: an oak log cut in the shape of a coffee bean, glowing at its core.

![Ember & Oak logo: without vs. with creative-source](./examples/images/round-2/compare-2.jpg)

**3. ‘Low Tide’ album cover.** A sunset over the sea, versus the tide-rippled sand that low tide actually leaves behind.

![‘Low Tide’ album cover: without vs. with creative-source](./examples/images/round-2/compare-3.jpg)

**4. Children's book robot.** A friendly waving robot, versus a robot with a bird nesting in its head: a story in one frame.

![Children's book robot: without vs. with creative-source](./examples/images/round-2/compare-4.jpg)

**5. ‘The Last Train to Ashford’ book cover.** A foggy platform scene, versus a single ticket stamped *No return*. The second dropped the author name, which a real cover needs.

![‘The Last Train to Ashford’ book cover: without vs. with creative-source](./examples/images/round-2/compare-5.jpg)

**6. Finance app hero image.** A phone dashboard with coins and a card, versus a climb on coin stepping stones. The first shows the product more plainly; the second is more distinctive.

![Finance app hero image: without vs. with creative-source](./examples/images/round-2/compare-6.jpg)

First drafts, notes on each pair, and the SVG sources are in [`examples/images.md`](./examples/images.md).

### Text

Replies are unedited.

**Prompt:** *Suggest names for a note-taking app built for night-shift nurses.*

| | Without the skill | With the skill |
|---|---|---|
| **Shape** | 17 names in 4 groups, then top picks | 6 names in 3 directions, plus one deliberately risky option |
| **Starts with** | The list | The real need: something a nurse can find at 4am and trust with handoff notes |
| **Names** | Mostly night or handoff words: *Moonlog, Nocturne, Relay, Bridge, Owl Shift* | Taken from nurses' own world: *Penlight, Call Light, Report, Night Float* |
| **Ends with** | A tip about trademarks | Two questions that narrow the next round |

<details>
<summary><b>Without the skill</b>: full reply</summary>

Here are some options, grouped by the feeling each one gives:

**Night and quiet**
- **Nightjar**: a bird that's active at night. Short and easy to remember, and it hints at jotting things down.
- **Moonlog**: says plainly what it is, with a soft tone.
- **Lowlight**: fits the dim screens nurses use on dark wards.
- **Graveyard Notes**: borrows the "graveyard shift" slang nurses already use. It's a bit cheeky.
- **Nocturne**: sounds calm and polished.

**Handoff and continuity**
- **Handover**: what every night shift ends with, so the name explains the app's job.
- **Relay**: notes passed from one shift to the next.
- **Bridge**: covers the gap between the evening shift and the morning shift.
- **Carryover**: the things that have to make it to day shift.

**Clinical with some warmth**
- **Rounds**: short and familiar, and suggests checking on patients through the night.
- **Q2 Notes**: a nod to "every 2 hours" checks. Insiders will get it.
- **Vitals & Ink**
- **Chartside**: like "bedside," but for notes.

**Playful**
- **3AM**: memorable, and every night nurse knows what 3 a.m. feels like.
- **Owl Shift**
- **Midnight Rounds**
- **Dimlit**

**My top picks:** **Nightjar** if you want a brand that stands out, **Handover** if you want people to know what it does right away, and **Lowlight** for a name that hints at a dark-mode, gentle-on-tired-eyes design.

Before you choose, check trademarks and app store listings, since names like Relay and Bridge are probably already taken in health tech. Also think about how the name sounds when one nurse recommends it to another out loud. Short names that only spell one way, like Nightjar or Rounds, work best for that.

</details>

<details>
<summary><b>With the skill</b>: full reply</summary>

The name has to be something a nurse can say or find quickly at 4am. It should feel like it was made for them, and it should be serious enough that they'd trust it with notes for handoff.

**1. Named after the tools they already carry**
- **Penlight.** Every nurse has one in their pocket. It's a small, focused light you can use without waking anyone, which is also what the app should be.
- **Call Light.** The thing that pulls them down the hallway all night. Here it's turned into something on their side.

**2. Named after the time of night**
- **Small Hours.** It sounds warmer and more literary than "Night Notes," and it describes the stretch from 2 to 5am when memory gets unreliable.
- **Third Watch.** A sailing term for the overnight shift. It treats night shift as a real post that someone has to hold, which is how they see it.

**3. Named after what the notes are for**
- **Report.** Nurses say "giving report" at shift change, so to them the word means handoff. Outsiders won't hear that, and that's fine. It's hard to trademark, though.
- **Night Float.** The hospital term for staff who cover overnight. Insiders will recognize it right away.

**The risky one:** **Graveyard.** Nurses joke this way among themselves, so it would make them laugh and feel seen. Hospital administrators, and anyone reading it next to a patient's name, may not like it. It works best if you're selling to nurses directly, not to hospitals.

My pick is **Penlight**. It's concrete, short, clinical without being cold, and it hasn't been used to death.

Which matters more to you: that it sounds medical, or that it sounds human? And will nurses pick this app themselves, or will hospitals buy it for them? The answers would narrow the next round.

</details>

Two more comparisons, a fiction opening and team offsite ideas, are in [`examples/with-vs-without.md`](./examples/with-vs-without.md). The offsite one shows the difference most clearly: a thorough generic list without the skill, and three concepts built around a single idea each with it.

---

## Installation

**Step 1: Add the marketplace**

```bash
/plugin marketplace add adityak74/cc-creativity-skills
```

**Step 2: Install the skill**

```bash
/plugin install creative-source@cc-creativity-skills
```

**Step 3: Use it**

The skill activates automatically when a task calls for creative work. You can also invoke it explicitly (plugin skills are namespaced by plugin name):

```
/creative-source:creative-source
```

**Installation scopes** — when prompted, choose:
- **User** (default): active across all your projects
- **Project**: shared with your team via `.claude/settings.json`
- **Local**: only in this repository

**Managing the skill**

```bash
# Disable without uninstalling
/plugin disable creative-source@cc-creativity-skills

# Uninstall
/plugin uninstall creative-source@cc-creativity-skills
```

---

## How This Skill Was Made

Seven books were fed whole into a single conversation. Not summarized. Not skimmed. Read — cover to cover — then held together until their overlapping truths became visible.

### Source Texts

| Book | Author |
|------|--------|
| The Creative Act | Rick Rubin |
| The Artist's Way | Julia Cameron |
| Creativity | Osho |
| Steal Like an Artist | Austin Kleon |
| Deep Work | Cal Newport |
| Atomic Habits | James Clear |
| Autobiography of a Yogi | Paramahansa Yogananda |

### The Process

No cherry-picking quotes. No chapter summaries stitched together.

The books were absorbed as a single body of knowledge — spiritual, practical, artistic, scientific — and then one question was asked: *What do all of these agree on about how creation actually works?*

The answer was distilled into a skill file where every word earns its place. Nothing was added for decoration. The ideas were then rewritten as steps a model can actually carry out within a single reply, with guardrails so that originality never overrides what the user asked for.

### What Each Book Contributed

| Book | Contribution |
|------|-------------|
| **Rubin** | The artist as channel. The phases of creation (Seed → Experiment → Craft → Completion), which shaped the skill's method. The ecstatic as compass. Beginner's mind. The ruthless edit. |
| **Cameron** | Morning pages as clearing practice. The inner critic as Censor. Artist dates as refilling the well. Creativity as spiritual electricity. |
| **Osho** | Creativity as the fragrance of freedom. Action vs. activity. The three C's: consciousness, compassion, creativity. Relaxation as the door to the divine. |
| **Kleon** | Steal like an artist. 1+1=3. Copy to find your voice. Side projects as the real work. Creativity is subtraction. |
| **Newport** | Deep work as the engine of mastery. Distraction as the enemy of depth. Ritualized focus. Deliberate disconnection. |
| **Clear** | 1% daily improvement. Systems over goals. Identity-based habits. The compound effect of small creative acts. Environment design. |
| **Yogananda** | Concentration as the gateway to the infinite. Devotion to practice. The surrender that enables receiving. Stillness as the origin of power. |

### The Rule

One rule governed the writing: **no filler**. Every word had to carry meaning. If a sentence could be removed without losing something essential, it was removed. The skill is short not because the source material was thin, but because distillation means reduction — the volume decreases, the flavor intensifies.

---

## Repository Structure

```text
.
├── .claude-plugin/
│   └── marketplace.json          # Plugin marketplace manifest
├── examples/
│   ├── with-vs-without.md        # Text replies with and without the skill
│   ├── images.md                 # Image comparisons, both rounds, with notes
│   └── images/                   # Rendered comparisons and SVG sources
└── plugins/
    └── creative-source/
        ├── .claude-plugin/
        │   └── plugin.json       # Plugin manifest
        ├── README.md             # Plugin documentation
        └── skills/
            └── creative-source/
                └── SKILL.md      # Skill definition loaded by Claude Code
```

---

## Contributing

Contributions welcome. If you have a skill that belongs in this collection — another lens on creativity, a complementary framework, a domain-specific variation — open a PR.

1. Fork the repo and create a branch: `skill/your-skill-name`
2. Add your skill under `plugins/<skill-name>/skills/<skill-name>/SKILL.md`
3. Register it in `.claude-plugin/marketplace.json`
4. Open a pull request with a clear description of what the skill does and when it activates

---

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI installed

---

## License

[MIT](./LICENSE)
