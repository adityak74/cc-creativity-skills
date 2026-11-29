# With vs. without creative-source

Each prompt was run twice in a fresh, headless Claude Code session (`claude -p`), with the same model and an empty working directory. The replies below are unedited.

- **Without:** the plain prompt, with skills disabled (`--disable-slash-commands`).
- **With:** the plugin loaded from this repo (`--plugin-dir plugins/creative-source`) and the skill invoked explicitly (`/creative-source:creative-source <prompt>`).

Model output varies from run to run, so treat these as one sample each, not a benchmark.

---

## 1. Naming

**Prompt:** Suggest names for a note-taking app built for night-shift nurses.

### Without the skill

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

### With the skill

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

---

## 2. Fiction opening

**Prompt:** Write the opening paragraph of a short story about a lighthouse keeper.

### Without the skill

For thirty-one years, Elias Marrow had climbed the hundred and twelve iron steps of the Carrick Point light every evening at dusk, and in all that time the sea had never once asked him for anything. It took, of course: it took boats, and sometimes the men in them; it took the paint off the railings and the feeling from his fingers each February. But it never *asked*. So when he reached the lamp room on the last night of October and found a woman's handprint pressed into the salt-fog on the inside of the glass, small and wet and still dripping, he set down his oil can very carefully. He was the only living soul on the island. He knew that the way he knew the tides. What he didn't know was who had come up the stairs ahead of him.

### With the skill

#### Three directions

**1. The logbook**

> Wind SW, moderate. Visibility eleven miles. Lamp lit 16:42, extinguished 07:15. Replaced the gasket on the north storm pane. One gannet struck the glass at 02:00; stunned, not killed, flew off at first light. Ate the last of the tinned peaches. Mrs. Pell's boy came out with the supply boat and asked whether I get lonely, and I told him no, which is not a lie I am obliged to record. Barometer falling.

*Thinking:* The story is told through a form that has no room for feelings, so the one feeling that gets through lands harder. Some readers will find it too dry, but that dryness is the point.

**2. The obsolete keeper**

> The Coast Guard automated the Tanner Point light in the spring of 1991. That meant a man in a van drove out with a sealed grey box, bolted it to the wall beside the lamp, and shook Walter's hand for slightly too long. From now on the box would do everything. It would sense dusk and turn the light on, and sense dawn and turn it off. Walter was free to go. He thanked the man and watched the van bounce back up the gravel road. Then at 4:51 that afternoon he climbed the hundred and fourteen steps to stand beside the box and make sure it knew what it was doing. He has done this every evening for thirty-one years.

*Thinking:* This version is about duty that outlives its purpose. It's funny on the surface and sad underneath, and the last line sets up the whole story.

**3. The silence**

> For nine years Ines has slept in pieces exactly four seconds long. That is the period of the Kerrow light: one white flash, then dark, then the flash again, sweeping across the ceiling of the keeper's cottage like someone checking on her. She no longer notices it. What she noticed, waking at three in the morning on the first of March, was that it had stopped. Without it the dark had a weight she'd forgotten, the way a house sounds wrong the instant the refrigerator cuts out.

*Thinking:* This one starts with an event, the light going out, but it's quiet and close to the body. The lighthouse is something she feels, not scenery.

All three skip the usual storm and shipwreck and use small details to carry the mood.

Which one feels closest? Or tell me what's missing, like the era, a darker or lighter tone, or a particular kind of story it needs to lead into.

---

## 3. Planning ideas

**Prompt:** Give me ideas for a team offsite for a 12-person remote engineering team.

### Without the skill

Here are offsite ideas for a 12-person remote engineering team, grouped by what they're best for.

#### Format first: pick your anchor
- **2–3 days in person** is the sweet spot for a remote team. One day is mostly travel and small talk, and four or more days tires people out.
- **Pick a central or cheap-to-reach city** (by total team flight cost), or a rental house or retreat venue an hour outside one.
- **Plan about 40% work and 60% connection.** Remote teams already work together every day. What they don't get is time to just hang out.

#### Work sessions (that are actually fun)
1. **Hack day with constraints.** Pairs or trios build something in 6 hours, like an internal tool, a fix for a pet-peeve bug, or something just for fun. Demo it over drinks.
2. **"Kill a sacred cow" session.** Everyone brings one process, tool or ritual they'd delete. Vote, and actually drop the top 2–3.
3. **Architecture whiteboard walk.** Draw the system from memory as a group. The gaps show you where knowledge is siloed and missing docs.
4. **Pre-mortem on next quarter.** "It's 6 months from now and the project failed. Why?" It surfaces risks people won't raise in a normal standup.
5. **Customer immersion.** Watch recorded user sessions together, or bring in a support or sales person to share their top complaints.
6. **Working agreements reset.** Agree on async vs. sync norms, review expectations, on-call fairness and meeting-free blocks.

#### Connection activities
7. **Cook a group dinner.** A hired chef-led class or a self-organized meal. Shared tasks beat sitting at a restaurant table.
8. **Escape room or puzzle hunt.** Engineers love these. Split into 3 teams of 4, then mix the groups for the second round.
9. **Outdoor half-day.** A hike, kayaking, a bike tour or a ropes course. Offer a low-key option so nobody feels left out.
10. **"Desk tour" lightning talks.** Five minutes each on something non-work: a hobby, a hometown, a weird skill.
11. **Build something physical.** A pottery or woodworking class, a Lego challenge, or a robotics kit.
12. **Game night.** Board games, Codenames, Wavelength. Put out a few tables and let people drift between them.
13. **Volunteer half-day.** Habitat-style builds or a food bank. It builds a lot of goodwill with very little planning.

#### Lighter or cheaper alternatives
- **Regional mini-meetups.** If people are clustered, run 2–3 local gatherings plus one shared virtual session.
- **Co-working week.** Rent an office in one city for a week. People come when they can, and you add a couple of planned dinners.
- **Virtual offsite** (if travel isn't possible). Mail everyone a kit for a cooking or tasting session, run a remote hack day, and play online games like Gartic Phone or GeoGuessr battles.

#### Sample 3-day agenda
| | Morning | Afternoon | Evening |
|---|---|---|---|
| **Day 1** | Arrivals | Light kickoff + lightning talks | Group dinner |
| **Day 2** | Pre-mortem / roadmap | Hack day | Demos + game night |
| **Day 3** | Working agreements | Outdoor activity | Optional farewell drinks, departures |

#### Tips that make or break it
- **Survey people first** about dietary needs, accessibility, travel limits, and whether they prefer something active or relaxed.
- **Keep the agenda loose.** Unscheduled time is where the best conversations happen.
- **Let people skip the drinking.** Offer at least one evening activity that isn't centered on alcohol.
- **Go home with 3–5 written commitments** that each have an owner, so the work sessions lead to something.
- **Don't make people present slides** about their quarter.

If you tell me your budget, where the team lives and what you most want out of it (bonding, planning or fixing a specific problem), I can narrow this down to a specific plan.

### With the skill

A remote team mostly knows each other as faces on video calls and names in Slack. Your offsite should spend its in-person time on things a video call can't do. Here are three directions, each built around a different idea.

#### 1. The Rube Goldberg Build
Rent a makerspace for a day. The team builds one long chain-reaction machine, with each pair making one stage. At the end it physically presses Enter on a real (harmless) deploy.
- **Why it fits:** It's integration work done in cardboard and marbles. Each stage has to hand off cleanly to the next, so you get interface negotiations, a failed "integration test" and a loud cheer when it finally runs end to end.
- **Why it works for engineers:** People who spend all day on abstractions get to work with physical things. The fun comes from the problem itself, so nobody has to manufacture team spirit.

#### 2. The Kitchen Brigade
Rent one large house with a serious kitchen and skip restaurants entirely. Each night the whole team cooks one dinner together, rotating roles: head chef, prep, line, plating, dishes.
- **Why it fits:** A busy kitchen works like incident response. There's time pressure, clear roles, called-out handoffs ("behind!", "two minutes on the sauce") and a shared result. You'll learn more about how someone handles pressure from one burnt risotto than from a quarter of standups.
- **Practical upside:** It's cheap, needs no facilitator and gives quieter people a defined role to step into.

#### 3. Everyone Walks With Everyone
Twelve people make 66 possible pairs. A round-robin schedule covers them in 11 rounds of 6 simultaneous 30-minute walks, which is about four rounds a day across three days. No agenda, but each pair gets one prompt card, like "What's something you're good at that never comes up at work?"
- **Why it fits:** Remote teams form cliques around time zones and shared repos. This is a deliberate way to break them up, and by the last day nobody is a stranger.
- **Practical upside:** It slots between any other activities, so it pairs well with #1 or #2.

#### Smaller add-ons
- **Teach-back hour:** Each person teaches a 20-minute non-work skill, like scoring bread, tying knots, picking locks or reading a tide chart. Twelve people gives you twelve lessons, enough to spread across the trip.
- **Delete Day:** A half-day hack session where only deletions count. The pair that safely removes the most dead code, flags or config wins. It's satisfying, it's useful and it gives the "work" part of the offsite a playful edge.
- **The polarizing option: a real improv class.** It needs a professional teacher, not a coworker running it. About a third of engineers will dread it, and I'm flagging that up front. But improv's core rule, "yes, and…", is the same skill as good code review and design discussion, and the people who resist it hardest often get the most out of it. Only do it if your team has some appetite for discomfort.

Which of these sounds closest to your team? If you share budget, number of days and whether everyone can travel (or if it has to be partly virtual), I can turn one into a full day-by-day plan.
