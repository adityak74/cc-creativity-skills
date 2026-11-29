# Images: with vs. without creative-source

Six visual prompts, each run in two fresh, headless Claude Code sessions with the same model:

- **Without:** the plain prompt, with skills disabled (`--disable-slash-commands`).
- **With:** this plugin loaded (`--plugin-dir plugins/creative-source`) and the skill invoked (`/creative-source:creative-source <prompt>`).

Each prompt asked for a self-contained SVG file (no external fonts or images) at a fixed size.

**Two rounds.** In round 1, neither session could see its own output. For round 2, each SVG was rendered to a PNG and handed back to the *same* session with the same instruction: *look at it, fix anything broken, and make it stronger*. Both conditions got the same feedback loop. The images below are unedited renders; the SVG sources for both rounds are in [`images/svg/`](./images/svg/).

Each result is a single sample, so treat these as illustrations, not a benchmark. The notes are a human reading of the pairs, including where the version without the skill is better.

---

## 1. Summer night market poster

**Without:** Dusk sky, full moon, string lights, striped stalls.  

**With:** A view from above of the parking lot behind a hardware store, with canopies in the parking spaces and specific copy ("6 PM till the last bulb goes out").  

**Note:** The night lot and the copy carry the idea, but the pickup truck still reads oddly after the fix.

**Round 2 (after self-review)**

![Summer night market poster, round 2](./images/round-2/compare-1.jpg)

<details>
<summary>Round 1 (first attempt)</summary>

![Summer night market poster, round 1](./images/round-1/compare-1.jpg)

</details>

---

## 2. Ember & Oak logo

**Without:** Round badge with a flame, a coffee bean and oak leaves.  

**With:** The end of an oak log shaped like a coffee bean, with growth rings glowing ember-orange at the centre. One mark for both words.  

**Note:** The badge is polished but stacks three separate symbols.

**Round 2 (after self-review)**

![Ember & Oak logo, round 2](./images/round-2/compare-2.jpg)

<details>
<summary>Round 1 (first attempt)</summary>

![Ember & Oak logo, round 1](./images/round-1/compare-2.jpg)

</details>

---

## 3. ‘Low Tide’ album cover

**Without:** A sunset over the sea with a light path on the water.  

**With:** Rippled wet sand left by the tide, one tide pool, and a small tide gauge.  

**Note:** Shows *low tide* itself rather than the ocean in general.

**Round 2 (after self-review)**

![‘Low Tide’ album cover, round 2](./images/round-2/compare-3.jpg)

<details>
<summary>Round 1 (first attempt)</summary>

![‘Low Tide’ album cover, round 1](./images/round-1/compare-3.jpg)

</details>

---

## 4. Children's book robot

**Without:** A friendly robot waving and holding a flower.  

**With:** A robot with a bird nesting in its open head-lid, a bandage on its chest, and a dandelion in its hand.  

**Note:** The second one suggests a story; the first is a character sheet.

**Round 2 (after self-review)**

![Children's book robot, round 2](./images/round-2/compare-4.jpg)

<details>
<summary>Round 1 (first attempt)</summary>

![Children's book robot, round 1](./images/round-1/compare-4.jpg)

</details>

---

## 5. ‘The Last Train to Ashford’ book cover

**Without:** A figure on a foggy platform as a train's light approaches, with a tagline and an author name.  

**With:** A single third-class ticket to Ashford stamped *No return*, over empty tracks.  

**Note:** The concept is stronger, but it dropped the author name and tagline, which a real cover needs.

**Round 2 (after self-review)**

![‘The Last Train to Ashford’ book cover, round 2](./images/round-2/compare-5.jpg)

<details>
<summary>Round 1 (first attempt)</summary>

![‘The Last Train to Ashford’ book cover, round 1](./images/round-1/compare-5.jpg)

</details>

---

## 6. Finance app hero image

**Without:** A phone dashboard, a credit card, stacks of coins and a growing plant.  

**With:** A walker climbing a hill on stepping-stone coin stacks toward a money tree.  

**Note:** Without the skill, the image is more conventional but shows the product. With it, the image is more distinctive but harder to read as "finance app" at a glance.

**Round 2 (after self-review)**

![Finance app hero image, round 2](./images/round-2/compare-6.jpg)

<details>
<summary>Round 1 (first attempt)</summary>

![Finance app hero image, round 1](./images/round-1/compare-6.jpg)

</details>
