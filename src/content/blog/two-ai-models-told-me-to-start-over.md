---
title: 'Two AI models told me to start over. A third helped me finish.'
description: 'What a Brisbane brunch, three AI models and a baby’s pram taught me about getting a second opinion from AI.'
pubDate: 2026-12-14
image: '/cards/ai-brunch.jpg'
lifeImage: '/cards/ai-brunch-square.jpg'
draft: false
---

One of the most interesting suggestions I’ve received from an AI model
recently was to check whether a café in Brisbane had enough room for a pram.

Let me explain.

I’ve been spending quite a bit of time lately experimenting with different
AI models. I regularly use Claude, GPT, Grok, a few local models and, more
recently, Google’s Gemini 4 Neon.

Part of my work involves a project for an AI lab, and I needed to create a
sample task to validate whether the project was feasible.

The task itself was fairly relatable. Organise a brunch for a large group
of friends in Brisbane.

It sounds simple enough. But when you start thinking about everything
involved in organising something like that in real life, things get
interesting quite quickly.

I’d been working with OpenAI’s Astra and Anthropic’s Claude Fable for
pretty much the entire process. Both had been incredibly useful.

After several rounds of improvements, however, they reached roughly the
same conclusion. We’d probably exhausted what we could do with this
particular task, and I’d be better off starting from scratch.

I disagreed.

From my experience designing these types of tasks, I could still see
several things worth improving.

So I decided to give Neon a go.

## The thing about the pram

I asked Neon to look at the task with a fresh pair of eyes, and it came
back with several interesting suggestions that neither of the other models
had raised.

One of my friends had recently had a baby. Neon picked up on that and
suggested checking with the cafés whether they had enough space to
accommodate a pram.

A relatively small detail. But a very human one.

And from a task design perspective, particularly interesting.

There’s a considerable difference between explicitly asking an AI to find
a café with enough room for a pram and mentioning that one of your friends
has recently had a baby, then seeing whether the AI makes that connection
itself.

The first tests whether it can follow an instruction.

The second tests whether it can anticipate something you might reasonably
need without being explicitly told.

That was one of several suggestions Neon made, and I ended up finishing
the task working exclusively with it.

Which got me thinking.

## Are the models becoming too similar?

I’ve had a suspicion for a while that some of the leading AI models are
becoming increasingly similar in the way they approach problems.

Despite switching between them, I sometimes find myself getting remarkably
similar suggestions, assumptions and conclusions.

My initial theory was that some of this might come down to how they were
trained.

There’s certainly some shared history between OpenAI and Anthropic. Before
co-founding Anthropic, Dario Amodei was Vice President of Research at
OpenAI and [helped develop GPT-2 and GPT-3](https://openai.com/index/organizational-update/).

Google, meanwhile, has access to an interesting combination of training
data. Its [Gemini 4 Argon model card](https://deepmind.google/models/model-cards/gemini-4-argon/)
describes a dataset that includes material from the public web, licensed
content, synthetic data and data from Google’s own products and operations.
[Gemini 4 Carbon](https://deepmind.google/models/model-cards/gemini-4-carbon/)
is based on Argon, and [Neon](https://deepmind.google/models/model-cards/gemini-4-neon/)
was adapted from Carbon.

Of course, [OpenAI](https://help.openai.com/en/articles/7842364-how-chatgpt-and-our-foundation-models-are-developed)
and [Anthropic](https://www.anthropic.com/transparency) also use data
beyond what’s publicly available on the internet.

The reality is that none of these companies disclose enough about their
training processes for me to confidently establish how similar or different
their models really are under the hood.

But while researching this, I came across something particularly interesting.

## Great models can make the same mistakes

A [study published at ICML in 2025](https://proceedings.mlr.press/v267/kim25e.html)
evaluated more than 350 large language models across different benchmarks
and a résumé-screening task.

The researchers found that models frequently made the same mistakes.

On one of the benchmarks, when two models got a question wrong, they
selected the same incorrect answer around 60% of the time. Randomly
choosing between the three incorrect answers would have produced roughly
33% agreement.

What I found particularly interesting was that larger, more accurate
models tended to have more highly correlated errors, even when they came
from different companies and used different architectures.

The study looked at very different tasks from the one I was working on,
but it raises an interesting question.

**How independent is your second opinion when you ask another AI model?**

## Was it actually Neon?

There’s another perfectly reasonable explanation for what happened.

Neon had the benefit of a fresh conversation.

Astra and Fable had been through multiple iterations of the same task with
me. Both had accumulated context, previous decisions and assumptions about
what we were trying to achieve.

Neon came in without any of that history.

There’s some interesting [research from Microsoft Research](https://www.microsoft.com/en-us/research/publication/llms-get-lost-in-multi-turn-conversation/)
showing how models can become overly reliant on assumptions they make
early in a conversation, even as more information becomes available.

Would Astra or Fable have picked up on the pram if I’d opened a new
conversation?

Possibly.

Would starting from scratch have been quicker?

Perhaps.

I didn’t test either of those scenarios. I was trying to finish a task,
and I did.

## How I’m approaching this going forward

The next time I find myself in a similar situation, I’m going to try
something slightly different.

I’ll give the same task and the same brief to several models in fresh
conversations, including the ones I was already working with, without
telling them what the others have suggested.

And I’ll ask each of them three questions.

- What would you keep?
- What am I overlooking?
- What would justify starting again?

Then I’ll compare the suggestions against what I’m actually trying to
achieve.

I still think benchmarks are useful. And I’m certainly not suggesting
that Neon is a better model than Astra or Fable based on this experience.

But I’m becoming increasingly interested in how different models
complement each other.

Because if I already have an incredibly capable AI model helping me with
my work, I’m not sure I need another one that does very similar things
5% better.

**I’d quite like one that remembers to ask about the pram.**
