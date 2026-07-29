# Source Narrative — Task 5 Script

This narrative was used as the voiceover script for both synthetic-media attempts in Task 06 (Deep Fake).

It was originally written in Task 05 to evaluate the `Task5-descriptive-stats` repository, which tests whether an LLM (Gemini 3 Flash) can reliably perform descriptive statistical analysis on small datasets.

---

## Script

> Two games. That's all it takes to decide whether a machine can be trusted to do math with words.
>
> The Task5-descriptive-stats repo is a compact study in AI reliability. It starts with a single CSV — syracuse_wla_2026.csv — containing exactly two rows: Syracuse Women's Lacrosse's losses to Maryland (5–9) and North Carolina (9–13) in February 2026. Tiny data. Big question: can an LLM reason about data like an analyst, or does it just sound convincing while getting the numbers wrong?
>
> The researcher built a small evaluation framework. A ground_truth.py script computed real statistics using Pandas — means, totals, and derived metrics like Offensive Efficiency and a custom "Game Changer Score." Then they put Gemini 3 Flash through two phases.
>
> Phase A was factual: how many games, wins, losses, highest combined score. The model nailed every query, correctly handling the edge case of a winless team.
>
> Phase B tested judgment. Asked whether to focus on offense or defense, the LLM initially fell back on common sense: "You lost both games, so fix the defense." But when given explicit metrics — Offensive Efficiency, Defensive Impact — it recalculated entirely. It found the team's conversion rate was 0.241, well below the 0.300 benchmark, and pivoted: fix the shooting, not the defense. A smarter answer, but only reached when forced to define its terms.
>
> The repo also stress-tests the limits. At 200 rows, accuracy held. At 1,000 rows, conversational summation drifted by 0.3%. A Pearson correlation estimate (0.65) was 7% off the programmatic truth (0.6063). The conclusion, documented across comparison tables and response logs: LLMs are excellent qualitative reasoning partners for small datasets — but without code execution and explicit metrics, they're just one bad sum away from sounding confident and being wrong.

---

## Notes

- **Length:** ~250 words / ~1,460 characters
- **Duration:** ~2:26 at natural speaking pace
- **Tone:** Analytical, slightly informal, narrative-driven. Written to sound conversational while reporting technical findings.
- **Purpose:** A human-authored control text against which synthetic speech and video could be evaluated. The same script was fed into ElevenLabs (Attempt #1, audio) and HeyGen (Attempt #2, video).