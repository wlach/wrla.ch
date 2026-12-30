---
tags: [llms, recurse]
---

# Keeping the human in the loop

As I've been moving more of my programming work to large language models, 
I've been struggling to find ways to stay involved and engaged with
*the process* of developing software, if not in exactly the same way I was
before.

Here's some field notes on things I've been trying in my day to day (design, review, and 
editing). It's hard to "prove" that they have improved the quality or
velocity of my work, though my intuition is that they have. I am even more sure they have
made me happier.

## Design

Design was the first area I wanted to focus on. How do we ensure that the
result of an AI-assisted development session is what you *actually* want to
see? I'm still not totally sure, but I feel like part of the answer has
to be the good old design doc.

Inspired by a mash-up of [industrial empathy](https://www.industrialempathy.com/), 
[adrs](https://adr.github.io/), and database migration software, I came up with 
a short pattern of specifying implementation requirements (Implementation Decision
Records aka IDRs) as markdown files and a package ([idr-tools]) for creating and linting
them. A year in, I've been pretty happy with how it's all worked out.

While I've found LLMs are slowly getting better at filling in IDRs and 
creating plausible specifications, I still try to do as much as I can around developing a
coherent problem statement, goals and non-goals. I've found this helps shape a much better
end result than letting an LLM decide by itself what to do.

After quite a bit of experience using them, I recently updated idr-tools to
emphasize a more iterative workflow where the IDR is created in concert with
the implementation. Rough drafts, working notes, etc. are encouraged. I 
think this is more realistic about the nature of complex work, where the right
design is discovered along the way.

I'm aware that there are tons and tons of other projects in the general space of
"specifications for LLMs", though I feel idr-tools is fairly unique in its simplicity
and lack of opinions on how to use it. I use IDRs in a bunch of different ways depending
on the size of the work and my goals (communication to an LLM, communication to myself,
and communication to others) and that's totally ok.

## Review

A couple months ago, I discovered [skepsis] which is just a lovely tool for reviewing
and commenting on AI-generated diffs (and only the diff). 

![skepsis](./skepsis.png)

The main thing I love about this approach is that you can provide feedback in *context*:
before skepsis I would frequently have long prompts that said something to the effect of
`(1) this is wrong (2) this other thing is also wrong (3) yet another thing in baz.py:42 could be improved...`.

Skepsis is different. It's a bit like reviewing on GitHub, only terser (there's less of a need
to spare an LLM's feelings) and with a faster feedback loop. I find it a particularly useful
step to use skepsis before asking another human to look at my work. Also works great for
collaborating on an IDR.

I enjoyed using it so much I developed a [small skill](https://github.com/wlach/skepsis-skill) 
for opening it, which I use almost every day.

## Editing

But sometimes review isn't enough and you just want to get into the weeds. Initially, 
I had my editor open with the repository but as the number of worktrees I had
proliferated this started to get a bit unwieldy. Where were those project files again?

This inspired yet another mini project I'm calling [edit-here].

It's a combination of skill and small tool that can open any file inside your editor,
where you can edit and adjust as you please. Currently Emacs and Visual Studio Code are
supported. Follow the instructions and just tell your agent that you want to open a file
or directory with edit-here. It'll tell you what else you need to do. It even works on remote
machines or environments, via ssh integration.

I've found this an especially powerful combination with IDRs, where I might want the agent
to create an initial template and then hand off to me for writing the initial draft.

[idr-tools]: https://github.com/wlach/idr-tools
[skepsis]: https://github.com/oxidecomputer/skepsis
[edit-here]: https://github.com/wlach/edit-here
