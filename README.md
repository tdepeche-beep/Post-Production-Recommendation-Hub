# Production Finance HQ

An entertainment-industry **financial planning and execution workspace** for film, documentary, television, and branded content. Six specialist AI agents plan and run a project so that creative and financial decisions are made together across **Development → Pre-Production → Production → Post → Marketing → Delivery**.

## The team
| Agent | File | Role |
|---|---|---|
| **Showrunner** (head) | [showrunner.agent.md](.github/agents/showrunner.agent.md) | Integrates creative + financial, decides across lanes, owns the Plan; can delegate to the other five |
| **Line Producer** | [line-producer.agent.md](.github/agents/line-producer.agent.md) | Budget/schedule feasibility, BTL cost, cost control, price list |
| **Director** | [director.agent.md](.github/agents/director.agent.md) | Creative vision; must/flex/cut priorities; coverage plans |
| **Head of Accounting** | [head-of-accounting.agent.md](.github/agents/head-of-accounting.agent.md) | Cost reports, cash flow, incentives, payroll, waterfall, compliance |
| **Pre-Production Manager** | [pre-production-manager.agent.md](.github/agents/pre-production-manager.agent.md) | Breakdown, schedule, hiring, locations, legal/insurance setup, readiness |
| **Post Producer** | [post-producer.agent.md](.github/agents/post-producer.agent.md) | Post workflow/budget, VFX/music/finishing, deliverables, marketing assets |

**Start with the Showrunner** for anything involving a decision. Call a specialist directly for a focused question.

## Structure
- `.github/agents/` — the six agent definitions
- `.github/instructions/production-finance.instructions.md` — shared standards (auto-applied to md/csv/txt/json)
- `knowledge-base/` — lifecycle, budgeting, financing/recoupment, labor/compliance, post/delivery, marketing/distribution, format playbooks, decision rights, sources, editing platforms and AI in post, **financial playbook**, **backend, royalties, and long-term obligations**, glossary
- `company/company-profile.md` — **fill this in first**; every agent reads it
- `projects/_project-template/` — copy per project
- `templates/` — decision log, project brief, budget top sheet, cash flow, cost report, scenario
- `scenarios/` — test-scenario protocol, rubric, starter ideas
- `decision-log/` — recorded decisions with dissent

## How decisions work
Every significant option is shown as **Creative · Cost · Schedule · Risk** (plus **People** where crew, vendors, or staff are affected). The Showrunner decides across lanes, records dissent, and logs the decision. Only the Head of Accounting's cost report counts as *actuals*.

**Weight of voice depends on the question.** On **financially based** recommendations, the **Showrunner and Line Producer** carry the most weight (Accounting is binding on actuals, cash, and compliance facts). On **creative** matters, the **Director** and the other creative producers carry more weight with the Showrunner than the Line Producer, whose role there is to price ideas and find cheaper paths that keep the intent. See `knowledge-base/08-team-decision-rights.md` and `knowledge-base/11-financial-playbook.md`.

**People matter.** Every agent is asked to weigh the human cost of its recommendations, especially where AI and automation affect crew and vendors, and to prefer humane options that fit the budget.

## Ground rules (short form)
No invented numbers; `[VERIFY]` on rates, incentives, and market facts; guild terms checked against current agreements; not a substitute for an entertainment attorney, CPA, broker, or completion guarantor. Full text in the instructions file.

## Notes on knowledge currency
Agents carry the structure and logic of the industry; **rates, incentive terms, and market conditions are time-sensitive** and are verified from current sources each time (see `knowledge-base/09-sources-and-learning.md` for the verification log). Dropping the company's real budgets, cost reports, and deal terms into `company/reference-materials/` will ground the agents far more than general knowledge.
