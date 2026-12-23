---
title: 'I built Worth a Run in a day'
description: 'How I used AI to start a monthly publication in a day, why I ended up with 29 logos and what makes me optimistic about the future of creators.'
pubDate: 2026-12-23
image: '/cards/worth-a-run/training-week.jpg'
lifeImage: '/showcase/worth-a-run-2.jpg'
draft: false
---

On Sunday evening I picked the final logo for [Worth a Run](https://wortharun.com/).

On Monday evening I did it again.

I know the first one was final because there’s a link to it in my notes
from Sunday labelled “Final mark”. When I asked AI to go through the
project files to help me write this post, it found 29 different versions
of the logo on my Mac.

<figure class="logo-studies">
  <div>
    <img src="/cards/worth-a-run/tick.svg" alt="A tick that ends in an arrow" />
    <img src="/cards/worth-a-run/pip.svg" alt="A smiling robot" />
    <img src="/cards/worth-a-run/stride.svg" alt="A sprinter" />
    <img src="/cards/worth-a-run/dash.svg" alt="A robot on the run" />
    <img src="/cards/worth-a-run/hare.svg" alt="A leaping hare" />
    <img src="/cards/worth-a-run/loop.svg" alt="A looping letter W" />
    <img src="/cards/worth-a-run/split.svg" alt="A speech bubble split diagonally" />
    <img src="/cards/worth-a-run/split-lift.svg" alt="A speech bubble that doubles as a runner wearing a headband" />
  </div>
  <figcaption>Eight of the 29. Sunday’s final logo is at the top left. Monday’s is at the bottom right.</figcaption>
</figure>

Somewhere between those two fairly definitive decisions I managed to
build a website, buy the domain, sort out the hosting, set up Instagram
and put together the first draft of a monthly publication about AI.

I checked the times. My first commit was at 8.54 pm on
Sunday. By 8.20 pm on Monday, the holding page was live on
[wortharun.com](https://wortharun.com/). I could read all ten stories on
my phone in a private preview. I’m still working through them before I
publish the first edition.

A few months ago I wrote about [building this website in an afternoon](/blog/how-i-built-this-website/).
So you’d be well within your rights to ask me what on earth took me a
whole day this time.

## What would you actually use an agent for?

If I asked you what you’d use an extra pair of hands for next week,
I reckon you’d have a few ideas. If I asked you what you’d use an AI
agent for, would you give me the same list?

That’s what I want to explore with Worth a Run. Each month I’ll pick
ten jobs you could give an AI agent, five for you and five for your
small business, and show you how to go about it.

Take the illustration at the top of this post. You can ask pretty much
any AI model to put together a running programme for you. I’m considerably
more interested in whether it can look at what you’ve actually been doing
on Strava, go through your calendar and find two mornings when you can
fit in a run.

Say you have half an hour free before a video call. Technically, you can
fit in a 30-minute run. I’d quite like the agent to allow me enough time
to have a shower as well.

## What I did with the rest of the day

One of the first things I asked AI to help me with was choosing a name.
We looked at 15, checked which domains were available and took three of
the names far enough that I could see what the publication would look
like under each one.

Funnily enough, one of the concerns with Worth a Run was that people
might think I was starting a running club. I’ve since given the logo a
headband and opened this article with a picture of a running shoe.

One of the most useful websites AI built for me that day was one I
never intended to publish. It let me switch between four logos and two
colour schemes and see each combination on the cover of Worth a Run,
on a phone and as a tiny icon. I was quite sold on pink and plum until
I could flick between the two versions of the same page.

I ended up going with orange and a very dark red. By then I already
had the cover illustration in pink. I asked OpenAI’s image generator
to keep the drawing and change the colour of the ink. I used the same
tool for the illustration at the top of this post.

For the build, I had AI break the work up into 48 tickets in Linear.
Each had a brief, a way to check the result and a list of anything that
needed to happen first. That last bit is particularly useful when you
have several agents working at the same time.

I used Claude Code to run several of those jobs overnight. While one
agent was building the website in Astro, others could check the answers
in the stories and draft a month’s worth of social posts. I’d give a
second agent the original brief and ask it to check the work independently.

One of those checks picked up a problem with a social post about
planning five dinners. The draft asked which of two meals should get the
last tin of tomatoes. When the agent went back through the recipes and
the shopping list, it found we had exactly enough tomatoes. We were
short of beans and cheese.

I find it quite amusing that I can now go to bed in Brisbane and have
one of the most sophisticated AI models in the world spend part of the
night doing a stocktake of a fictional pantry.

By Monday evening I’d bought the domain and we had the site running on
Cloudflare. Astro generates the pages ahead of time, so the site can
serve every story without having to talk to a database.

I’d been considering giving readers two buttons at the end of each
story, “I used this” and “I got stuck”. We worked out what we’d need
to store and I decided to leave the buttons out of the first edition.
We’ve since created local test databases to check things like what
happens if you tap twice when your internet is playing up. I can try
that without collecting a single reader’s data.

## The ideas I’d give a Sunday to

I’ve been writing software for about 20 years. Give me a weekend and
I’m fairly confident I can put a website on the internet. Ask me to
illustrate ten stories in a consistent style and I’d be interested to
know how flexible you are with the deadline.

I keep thinking about what that looks like the other way around.

One of the early examples I worked on for Worth a Run was a website
for a fictional pottery studio. Imagine you run that studio and every
April people start ringing to ask whether they’ve still got time to
make a mug for Mother’s Day.

You know when the classes are, how long the clay needs to dry, when
you fire the kiln and when someone can come back to glaze their mug.
You could put a little calculator on your website. Pick the date you
want to give someone a present and it’ll show you the last class you
can book and still get it home in time.

I can tell an AI agent in quite a bit of detail how to connect that
calculator to a booking system. You can tell it that you only fire the
kiln on Thursdays. Guess which bit of information determines whether
Mum gets her mug.

Would you pay me to build that for you? I have absolutely no idea.
Would you spend a Sunday afternoon making it yourself if you could
try it out with a customer on Monday?

That’s why I’m so optimistic about the future of creators. There’s a
whole category of things that are incredibly useful to a relatively
small number of people. The person who knows enough to make one might
never be able to justify paying someone like me to build it.

And even for those of us who can build it, there’s a considerable
difference between asking yourself which idea you’d be willing to
spend the next six months working on and which one you’d happily give
up a Sunday for.

**My second list is a hell of a lot longer.**
