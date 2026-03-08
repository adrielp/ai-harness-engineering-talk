---
layout: default
---

<h1 class="text-center">Part of the paved path is a harness!</h1>

<div class="flex items-end gap-8 mt-4 h-full">
  <img src="/img/ai-harness.png" class="flex-1 min-w-0 max-h-full object-contain rounded shadow" />
  <img src="/img/qr-code.png" class="w-42 object-contain rounded shadow" />
</div>

<!--
So it's really critical that the harness becomes part of the paved path.

If you're going to do AI Harness Engineering, then you need a harness.

A harness is the underlying foundation that supports the tools/products. For
example, the system prompt for these models is part of the harness. The agentic
cli utility, is part of the harness.

We can hook into that and create our own. And this harness, really becomes part
of the paved path to production. Bootstrapped and delivered to you machine
during setup, with the ability to init repository specific harnesses.

Supports ClaudeCode CLI, OpenCode, and Gemini CLI. I created the harness repo as
opensource, but a Grainger specific version has been mirrored internally. The QR
code takes you to the internal repository.

The model changes. The **workflow** stays the same.

This is the unlock. You're not locked into one AI. The harness is a workflow
pattern, not a vendor dependency.
-->

---
layout: default
---

<h1 class="flex items-center gap-2">Propagating the harness</h1>


<div class="mt-4" />

```bash {all}
# /init_harness — initialize the repository specific harness

# runs /init, creates folder structure, adds agentic patterns

→ Output..

AGENTS.md
thoughts/
├── shared/           # Team-wide documents
│   ├── tickets/      # Feature requests, bug reports, tasks
│   ├── plans/        # Implementation plans
│   └── research/     # Research documents and investigations
├── global/           # Cross-repository concerns
└── {username}/       # Personal notes (create your own)
    ├── tickets/
    └── plans/

```


<!--
This harness can be proliferated and can become part of the normal check
process.
-->

