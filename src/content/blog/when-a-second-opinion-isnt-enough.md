---
title: "When a second opinion isn't enough"
description: 'What planning a brunch in Brisbane taught me about asking AI for a fresh perspective.'
pubDate: 2026-12-14
image: '/cards/ai-brunch.jpg'
lifeImage: '/cards/ai-brunch-square.jpg'
draft: false
---

When a doctor recommends surgery, there’s a good chance you’ll want to get
a second opinion. And if both doctors arrive at the same conclusion,
you’ll probably feel considerably more comfortable going ahead with it.

With AI, it’s no different for me. I regularly find myself asking one AI
model for a second opinion on something I’ve been working on with another.
Sometimes I’m looking for reassurance that I’m heading in the right
direction. Other times I’m genuinely curious to see whether someone else
might pick up on something I’ve overlooked.

More recently, however, I found myself in a slightly unusual situation.
Two AI models I’d been working with had arrived at pretty much the same
conclusion, and I happened to disagree with both of them. So I decided to
seek a third opinion.

What I certainly wasn’t expecting was for that third opinion to involve a
baby’s pram and a café in Brisbane.

## The thing about the pram

As part of a project for an AI lab, I needed to design a sample task to
see whether the project was feasible. The idea was to organise brunch for
a large group of friends in Brisbane, which meant finding a café that
would suit everyone.

I’d been working with OpenAI’s Astra and Anthropic’s Claude Fable pretty
much the entire time. Both had been incredibly useful, but after several
rounds of improvements, they reckoned I’d taken this particular task about
as far as I could. I’d be better off starting from scratch.

Having designed a few of these tasks before, I could still see several
things worth improving. So I thought I’d try a little experiment. I
decided to keep my own ideas to myself and ask Google’s Gemini 4 Neon to
look at the task with a fresh pair of eyes. I was curious to see what it
would pick up on its own.

Interestingly, one of its suggestions hadn’t even occurred to me. I’d
mentioned that one of my friends had recently had a baby, and Neon
suggested checking whether the cafés had enough room for a pram.

It’s a relatively small detail, but it changes what you can learn from the
task. If I ask an AI to find me a café with enough room for a pram, I’m
testing whether it can follow an instruction. If all I tell it is that one
of my friends has recently had a baby, I get to see whether it thinks to
ask about the pram in the first place.

Neon made several other suggestions, and I ended up working exclusively
with it to finish the task. You could reasonably ask whether
I’d simply kept going until I got the answer I wanted. But I already
thought the task was worth keeping. What I hadn’t thought of was the pram.

## Are the models becoming too similar?

I often get very similar suggestions when I switch between AI models.
Never the same answer, but for lack of a better way of putting it, they
somehow *smell* the same.

Sometimes it’s the way they approach a problem, the assumptions they make
or even the things they overlook. And I’ve been wondering for a while how
much of that might have to do with the way these models were trained.

There’s certainly some shared history between OpenAI and Anthropic. Before
co-founding Anthropic, Dario Amodei was Vice President of Research at
OpenAI and
[helped develop GPT-2 and GPT-3](https://openai.com/index/organizational-update/).
That tells me very little, though, about how much of the same material
Astra and Fable might have seen during training.

Google’s
[Gemini 4 Argon model card](https://deepmind.google/models/model-cards/gemini-4-argon/)
describes a mix of material from the public web, licensed content,
synthetic data and data from Google’s own products and operations.
[Gemini 4 Carbon](https://deepmind.google/models/model-cards/gemini-4-carbon/)
is based on Argon, and
[Neon](https://deepmind.google/models/model-cards/gemini-4-neon/) was
adapted from Carbon.

Of course,
[OpenAI](https://help.openai.com/en/articles/7842364-how-chatgpt-and-our-foundation-models-are-developed)
and [Anthropic](https://www.anthropic.com/transparency) also use data
beyond what’s publicly available on the internet. I couldn’t work out how
much overlap there was from the information the three companies make
public. I did, however, come across some research on what happens when the
models get things wrong.

## Great models can make the same mistakes

When two models get a question wrong, how often do they give you the same
wrong answer? A
[study published at ICML in 2025](https://proceedings.mlr.press/v267/kim25e.html)
looked at this across more than 350 large language models, using a range
of benchmarks and a résumé-screening task.

On one of the benchmarks, there were three incorrect answers to choose
from. If two models had picked randomly from those three, you’d expect
them to agree about 33% of the time. When both models got a question
wrong, they actually chose the same answer around 60% of the time.

Then I came across [*Taught Alike, Graded Alike*](https://arxiv.org/abs/2612.02380),
a preprint by Liang Yue and Eric A. Vance released in December 2026. I
was particularly interested to see that the 12 newer models they tested
included both GPT-6.2 Astra and Claude Fable 5.2.

It turns out some of the answers in the benchmark’s own answer key were
wrong. Even after correcting the known errors in the key, the researchers
found that when two of those 12 models both got a question wrong, they
chose the same wrong answer 84% of the time. For the strongest group of
earlier models in the same study, that figure was 67%.

The researchers were looking at very different tasks from mine. Since
then, however, I’ve finished assessing the tasks and can confidently say
that the third opinion added considerable value. Interestingly enough,
when I went back to Astra and Fable with Neon’s suggestions, both thought
they were excellent additions.

It’s a bit like going back to your first doctor after seeking a second
opinion, explaining what the other doctor suggested and hearing them say,
“That’s actually a very good idea.”

At which point I’d probably be sitting there thinking, *well, why didn’t
you suggest it in the first place?*

## Was it actually Neon?

There’s quite a difference between recognising a good idea and coming up
with it. What I’m less sure about is whether I needed a different model
to come up with that idea or just a fresh conversation.

By the time Astra and Fable suggested starting again, I’d spent several
rounds working through the task with each of them. Along the way we’d made
a few decisions and quite a few assumptions. Looking back, I wonder how
many of those assumptions came from me.

Neon had the benefit of a fresh conversation. A
[study from Microsoft Research](https://www.microsoft.com/en-us/research/publication/llms-get-lost-in-multi-turn-conversation/)
found that models can rely too heavily on assumptions they make early in
a conversation, even as more information becomes available.

Would Astra or Fable have picked up on the pram if I’d opened a new
conversation? For that matter, would starting the task from scratch have
been quicker? I didn’t test either possibility. I was trying to finish a
task, and I did.

## How I’m approaching this going forward

Next time, I’ll open a fresh conversation with each of the models I’ve
been working with and bring in a few others as well. I’ll give them all
the same brief, leave out what the others have suggested and ask each of
them the same three questions.

- What would you keep?
- What am I overlooking?
- What would justify starting again?

Then I’ll compare their suggestions against what I’m trying to achieve. In
the case of the brunch, I could have had three models tell me the task was
worth keeping and still been no closer to working out how to improve it.

I still think benchmarks are useful, and I wouldn’t conclude from this
experience that Neon is a better model than Astra or Fable. What I’m
increasingly interested in is how well they complement each other. If I
already have an incredibly capable AI model helping me with my work, I’m
not sure I need another one that does very similar things 5% better.

**I’d quite like one that remembers to ask about the pram.**
