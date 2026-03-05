---
layout: image-right
image: /img/ai-shoved.png
---

# AI Was Shoved on Me

- 2010's were all about Machine Learning (ML)
- 2022 ChatGPT (generative pre-trained transformer) released
  - Glorified word calculators
- The AI hype machine.

<!--
For this talk, I was encouraged to tell a little bit about my story.

Give you some context, which will be the theme, around my history with AI.

Walk you through a little story.

In 2019, I experimented a bit with Machine Learning and Tensor Flow. I had this
idea for what I called ML Ops at the time.

Which was not the operations of ML, but rather using ML to automatically detect
changes in a multi-million line code base CI pipeline to automatically determine
the risk level of a change going to break the deployment.

It was cool, exciting, but realistic. After all, it was math applied to data.

Enter the end of 2022, Chat 'gipity' GPT came out. Data scientists made a break through
in Large Language Models.

Tried it, of course. Found it interesting that it could generate code. But
realistically, it was and still is just a glorified word calculator.

As AI models improved, leadership was throwing AI constantly in my face. I had
to use it. No matter what. I was fundamentally wrong if I chose to write code
any other way.

It's like you not liking sports and your friend non-stop talking about sports
and saying you have to like sports otherwise your wrong about life.

The slop was real. The pain from AI generated content from those around me,
wild and painful to review. Just because it worked, didn't mean it was good to
ship...

I found it to be valuable at some things, where my time was short, but terrible
at other things. Things I'd rather do. But I needed to really understand the
underlying foundation to be able to use it right. So I took my time.

GPT : type of neural network model that analyzes data and interprets it to
produce human-like output.
-->

---
layout: image-right
image: /img/vibe-coding.png
backgroundSize: contain
---

# <span v-mark="{ type: 'strike-through', color: '#ef4444', multiline: true }">We should be Vibe Coding</span>

- Long, conversational prompts
- Scolding the AI when it breaks something
- Hoping the next response is better

<div v-click class="mt-4 text-xl font-bold text-red-400">This is not engineering</div>

<div v-click class="mt-2 text-lg text-orange-400">Vibe coding is an anti-pattern</div>

<!--
Vibe coding is real. We've all done it. But it's fundamentally flawed because of
how LLMs work.
-->
---
layout: two-cols
class: items-center
---

# 12 Factor Agents

* Factor 2: Own your prompts
* Factor 3: Own your context window
* Factor 8: Own your control flow
* Factor 9: Compact errors into context window

::right::

<iframe
  src="https://www.youtube-nocookie.com/embed/8kMaTybvDUw"
  class="w-full h-60 rounded shadow"
  frameborder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
  allowfullscreen
/>

<!--
Mid last year I stumbled across 12 Factor Agents by Dex Horthy and learned about
context engineering.

I watched it because I was curious how much 12 Factor Agents was like 12 Factor
Apps; The twelve-factor app is a methodology for building software.

Was 12 Factor Agents going to be the methodology for building agents?  Yes.

The idea is simple, everything that goes into an LLM is context. This is fact.

The quality of that context is essential to getting a commensurate quality
response out of the LLM.

AKA: Garbage in - garbage out
-->

---
layout: default
---

<div class="flex flex-col items-center text-center h-full justify-center gap-6">

# Shipped a 99% AI-generated PR to OpenTelemetry Collector

<img src="/img/pr-merged.png" class="w-full object-contain rounded shadow" />

</div>

<!--
I took some of the workflows out of their repository and started to tune them
for my own use.

Read through the agents and the commands.

And I started to see the improved quality and speed with which code could be
generated.

So I put it to a real test. Shipping a pull request to the OpenTelemetry
collector.

I knew exactly what need to change, but I knew it would be tedious and I hadn't
found the time. So I wrote up the information needed to make context engineering
work well, ran through the workflow and one shot a PR.

I had never one shot a pull request in this repository before because of the
stringent requirements.

This change is in production for many adopters today.

So why am I telling you this story?
-->
