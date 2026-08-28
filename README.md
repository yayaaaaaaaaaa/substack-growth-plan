# 📈 Substack Growth Plan — Claude Skill

A Claude skill that creates **personalized newsletter growth plans** using Metric Tree thinking. It maps your real goal to a North Star metric, builds a three-layer KPI tree by growth stage, and delivers a visual 30-day action plan — as a shareable HTML artifact.

Built for creators who think like product managers.

---

## What it does

When you invoke this skill, Claude will:

1. **Interview you** conversationally about your newsletter, audience, and real 12-month goal
2. **Classify your growth stage** (Foundation → Acquisition → Engagement → Monetization)
3. **Define your North Star metric** — the one number that actually maps to what you want (not just "more subscribers")
4. **Build a Metric Tree** with three layers:
   - KPIs (output metrics)
   - Input metrics (levers you control)
   - Weekly behaviors (what you do each week)
5. **Deliver a visual artifact** — a clean, shareable HTML page with your Metric Tree diagram, 30-day action plan, success metrics table, and weekly checklist

---

## Example outputs

| Scenario | North Star assigned | Key diagnosis |
|---|---|---|
| 2 subscribers, goal = speaking gigs | Active subscribers (total × open rate ≥ 40%) | Same content on LinkedIn = no reason to subscribe |
| 80 subscribers, 45% open rate, zero replies | Replies + comments per issue | Open rate is healthy — fix the conversation, not the content |
| 340 subscribers, goal = paid tier | Paid subscribers / MRR | Focus on free→paid conversion, not new acquisition |

---

## How to install

### Option 1 — Save the `.skill` file
Download [`substack-growth-plan.skill`](./substack-growth-plan.skill) and open it in Claude (Cowork). A **Save skill** button appears if your account allows skill creation.

### Option 2 — Copy the SKILL.md
Copy the contents of [`SKILL.md`](./SKILL.md) into a new skill in your Claude environment.

---

## How to trigger it

Say any of the following (in Spanish or English):

- *"Quiero crecer en Substack, ¿me ayudas con un plan?"*
- *"Plan de crecimiento para mi newsletter"*
- *"Qué métricas debería medir en Substack"*
- *"Help me grow my newsletter"*
- *"What should I focus on to get more subscribers?"*
- *"Cómo aplico Metric Tree a mi newsletter"*

Or just share your newsletter URL and ask what to do next — the skill triggers proactively.

---

## Core principles baked in

The skill encodes lessons from analyzing the top newsletters in Spanish and English (Lenny's Newsletter, Aakash Gupta's Product Growth, Simón Muñoz's Estrategia de Producto, Guillermo Flor's Product Market Fit):

- **Distribution is almost always the bottleneck**, not content quality
- **LinkedIn posts that are "the same content" are not distribution** — they train your audience to not need your newsletter
- **At Stage 0, percentages lie** — 2/2 opens = 100% open rate = meaningless noise
- **The hero post is non-negotiable** — without it, visitors have no reason to subscribe
- **Substack Notes is the most underused native growth tool** — free distribution, 10 minutes per post
- **Collaborations are underused in Spanish** — almost nobody cross-promotes in Spanish-language newsletters

---

## Test cases

See [`evals/evals.json`](./evals/evals.json) for the 3 test scenarios used to validate the skill.

---

## Built by

[Day Arévalo](https://dayarevalo.medium.com) — Product Leader, 8+ years in fintech and digital product across LatAm and Europe.

- Substack: [@dayarvalo](https://substack.com/@dayarvalo)
- Medium: [@dayarevalo](https://medium.com/@dayarevalo)
- LinkedIn: [dayana-arevalo](https://linkedin.com/in/dayana-arevalo)

---

## Contributing

Issues and PRs welcome. If you improve the skill for a specific niche (fintech, SaaS, creators) or add new North Star mappings, open a PR.

---

## License

MIT
