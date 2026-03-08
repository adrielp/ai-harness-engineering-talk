---
layout: default
---

<h1 class="text-center">The Bootstrapped Workflow</h1>

<img v-if="$clicks >= 1" :src="'/img/workflow-animation.svg?' + $page" class="mx-auto h-80" />

<div v-click="2" class="text-center">

Each phase produces a **file on disk** — resumable, deterministic, reviewable.

</div>

<!--
Generally flow looks like this;
- research
- plan
- implement
- validate

You are the in the middle of the entire loop, but basically, all 'code' is
written by AI.

Each phase produces an artifact on the filesystem. The file system is the
memory. That's what makes it resumable and deterministic.

Let's look at each step in detail.
-->

---
layout: default
---

<h1 class="flex items-center gap-2">Phase 1: Research <mdi-magnify class="text-5xl text-blue-400" /></h1>

- Get a rough understanding of the problem
- Map the **blast radius** before touching anything.
- Write down the intent

<div class="mt-4" />

```bash {all}
# /research_codebase — understand before writing

codebase-locator: find affected files
codebase-analyzer: trace data flows

→ Output: thoughts/research/feature.md

# Intent and other research/references

→ Output: thoughts/tickets/feature.md
```


<!--
There are three main powers at your disposal here:
- A dedicated research_codebase command
- A dedicated web_research agent
- You

The way you use these may vary some in each situation.

I find myself doing more research on my own in a lot of cases. Sometimes I'll
put dedicated research links, docs urls, etc inside the ticket for other phases
to use. Sometimes I'll use research_codebase extensively when I'm unfamiliar
with the code.

The agent maps the codebase first. It writes a research.md that proves it
understands the problem before we let it touch code.

The key is, you end up with a ticket, links, code base research, and other
resources in advance of the next stage.

-->

---
layout: default
---

<h1 class="flex items-center gap-2">Phase 2: Plan `/create_plan` <mdi-file-document-outline class="text-5xl text-orange-400" /></h1>

```md {all}
# AGENTS.md — Working in This Repository

/create_plan @thoughts/tickets/feature.md


→ Output: thoughts/plans/feature.md

```

The recipe-first roadmap. The AI **stops guessing**.

<!--
The plan is the ground of truth, most important part. Whatever goes into this
place is what's going to be implemented.

Open your agentic tool and run the command. 

You can pass in the file directly, but you can also just tell it what to do.
-->

---
layout: default
---

<h1 class="flex items-center gap-2">Phase 3: Implement `/implement_plan` <mdi-code-braces class="text-5xl text-purple-400" /></h1>

```bash {all}

/implement_plan @thoughts/plans/feature.md

# Agent executes phase by phase
# Checks off tasks as it goes
# Stops at phase boundaries for validation

→ Output: working code + updated plan checkboxes
```

Incremental. Bounded. **Never free-range.**

Actually deterministic 99.8% of the time.

<!--

If it's in the plan, it'll end up in the code.

Implement plan goes through and sequentially implements the plan. If you have to
compact, if the agent dies, or if AWS Bedrock is down, you have a plan you can
continue implementing.

Implementation becomes a disciplined exercise with no sprawling changes.
-->

---
layout: default
---

<h1 class="flex items-center gap-2">Phase 4: Validate <mdi-check-circle-outline class="text-5xl text-green-400" /></h1>

```bash {all}

/validate_plan @thoughts/plans/feature.md

# Agent runs the success criteria
# Agent runs through the plan to check if everything's been done
# Ensures any code specific tests, etc have been run.
npm run build && npm test
→ Output: validation-report.md
   - PASS: all 12 criteria met
   - DEVIATION: none

```

Objective. Against the **original plan**. No vibes.

<!--
Validation is the agent checking its own work against the plan's success
criteria. It generates a report. No human needed for the first pass.

Validation comes in many facets.

There's a dedicated skill to this.

But there's also the human validation, and behavior validation which we'll talk
about in a talk later this week.

-->

---
layout: statement
---

# Context is a budget

<span v-mark.underline="{ color: '#f97316' }">More ≠ better.</span>

Every token you add is a token you can't use for reasoning.

<!--
This is counterintuitive. Engineers want to give AI everything. But focused
context wins. Compress aggressively.
-->

---
layout: fact
---

# Intentional Compaction

Keep context <span v-mark.box="{ color: '#f97316' }">below 50%</span>

Use the **filesystem** as persistent memory — not the context window.

<!--
But good rule of thumb is to compact between phases.

So between each of these phases, it's usually good to just compact
intentionally. Most agentics tools will provide a /compact command. Which
squashes the entire context/chat into a summarized version.

More context does not mean more accuracy. Vercel found that stripping agents to
basic bash and file access often outperforms complex retrieval systems.

Compacting is part of the harness - addressing issues that may arise.
-->

---
layout: default
---

<h1 class="flex items-center gap-2">Security HAS to be in the harness.<mdi-shield-lock-outline class="text-5xl text-red-400" /></h1>

Every AI-assisted change runs the gauntlet:

- **SAST & SCA** - Snyk scans on every diff
- **Secret scanning** - Gitleaks pre-commit hooks
- **SBOM generation** - supply chain for new deps
- **Automated Governance** - attestation of changes and security scan, tests,
  etc.


<div class="mt-4" />

And observability, has to shift left too. The paved path is required.

<!--
A word of caution.

For AI generated code security has to be at the forefront.

Now, I've always disliked this phrasing, because when everything shifts, there's
nothing right. So just think of it being a practice that underpins software
development and implement it in your harness.

AI agents introduce dependencies fast. Security can't be an afterthought. The
harness should account for this, being able to run checks locally and
automatically before landing the pull request.

The local experience is really important, and these harness guard rails are
essential. By the time you push it to the repository, it might be too late.
Reduce impact area.

https://cybernews.com/security/claude-powered-ai-bot-compromises-five-github-repositories/


The paved path to production is even more critical than before.

We'll talk about observability in a talk later this week.
-->

---
layout: image
image: /img/owasp.png
---

<!--
Just in case you haven't seen them, these are the OWASP Top 10's for LLMs.

These are huge, and the vulnerabilities and attack service is absolutely wild.
Entire repositories are getting deleted because of prompt injection. These are
serious.

But these can be countered if you think about Security first and imbed a
security mindset into your harness.

-->

---
layout: default
hide: true
---

# Own Your Control Flow

The harness uses a **context-aware state machine**:

| Mode | Allowed Tools |
|------|---------------|
| Research | Read, Glob, Grep |
| Plan | Read, Write (plans only) |
| Implement | All file tools |
| Validate | Read, Bash (test runners) |

<!--
In Research Mode, the agent cannot run Write commands. In Validation Mode, it
can't modify source. The harness enforces this structurally.
-->
