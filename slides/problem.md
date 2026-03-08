---
layout: statement
---

# Models are at a plateau

AI writes code fast. But fast code ≠ <span v-mark.circle="{ color: '#f97316' }">shippable</span> code.

<!--
Every is focusing on hard coding tools into models to make them better,
meanwhile, selling you their agentic tools and frameworks to recoup their costs.

All in the guise of going faster and increased productivity.

Speed without structure creates chaos. We're getting faster at the wrong thing.
-->

---
layout: fact
---

# We solve this through AI Harness Engineering

<!--
Our solution has to live at the harness layer.

What is AI Harness Engineering?
-->

---
layout: quote
---

"When you see a bad behavior, correct it at the **harness layer**. Build tooling to prevent or course-correct. Move from the product to the harness for the product."

<div class="mt-4 text-right text-sm opacity-60">— Mitchell Hashimoto</div>

<!--

I heard this first from Dex, but Mitchel Hashimoto's simple definition really
resonated.

Mitchell said this and it crystallized everything. Don't fight the AI in chat.
Fix the system.

AI is a tool. Why wouldn't we want to optimize the tool for correctness and
performance like we do with other tools. Seems obvious, right? 
-->

---
layout: image
image: /img/12-factor.png
---

<!--
And this comes full circle because we have a set of principals we can leverage
to apply when adjusting the harness.
--> 

---
layout: two-cols-header
---

# Common Failure Patterns

::left::
**Failures**
- Context bloat
- Long chats
- Lost state
- Not following the plan
- Compounding errors

::right::
<div v-click>

**Harness Solutions**
- Aggressive bounding
- Small Batch Delivery - A sensible default
- Intentional Compaction
- Deterministic retry logic
- Filesystem as memory
- No scolding, just directness

</div>

<!--
Here's some common failure modes I've seen in AI assisted engineering.

The context window gets blown through - because hey, the hype says their context
window is amazingly large. (this uses more memory, more electricity, and has
significantly declines in accuracy -- 29.9 point drops in 128K tokens universal
degradation) https://arxiv.org/html/2509.09677v2 & https://www.morphllm.com/largest-context-window-llm

Long chats that go on forever

AI going off the rails and not following the plan (windsurf story)

Telling the AI it did the wrong thing - aka a scolding loop

These three failures kill every AI coding project. The harness addresses each
one structurally, not conversationally.

Agressive bounding and small batch delivery - DORA Capabilities, which we know a
subset of them as the sensible defaults, are even MORE important in the AI
space.

Intentionally compacting at 40/50% of the context window - produces better
results with less degradation.

Determinis retry logic.

Filesystem as memory

No scolding or saying "that's great" - just fact - minimal fluff.

-->

---
layout: fact
---

# Scolding makes it worse

The error becomes part of the context. The next most probable token — is another
mistake.

<!--
This is the key insight. Scolding an LLM statistically increases the chance of
the next error. You're training it to fail.
-->
