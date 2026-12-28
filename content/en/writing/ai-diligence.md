---
title: "Own the result: Diligence, the fourth D of AI Fluency"
seoTitle: "AI diligence: choosing tools, being open, owning results"
date: 2026-12-03T10:00:00-04:00
draft: false
translationKey: "ai-fluency-diligence"
categories: ["Technology"]
tags: ["ai-fluency", "generative-ai"]
description: "Episode 5 of AI Fluency, the last. Diligence, taking responsibility for what you do with AI: the tools you choose, honesty about AI's role and owning what you ship."
---

*Fifth and last episode of **AI Fluency**, a series that walks through the AI
Fluency Framework one competency at a time. [Episode 1](/writing/ai-fluency-mapped/)
drew the whole map, [episode 2](/writing/ai-delegation/) walked Delegation, the
decision made before you type, [episode 3](/writing/ai-description/) walked
Description, what you type, and [episode 4](/writing/ai-discernment/) walked
Discernment, what you do with the answer; this one is about what happens after
the answer leaves your screen.*

---

It is Monday, nine in the morning, and the Black Friday coupon is due to go live
today. Over the weekend the second round came back from the AI with the four
problems of Friday morning fixed: the rule is checked again whenever the payment
method changes, guest checkout counts customers by email address, and the tests
for both cases were written before the code. A colleague reviewed it, the
pipeline is green, and the merge button is waiting for you. Every competency of
the last three episodes has done its job, and yet the question Friday ended on is
still open, because none of them says who answers for the coupon when the first
customer uses it, who should be told that an AI wrote most of it, and whether the
tool you used was the right one to trust with the payment code in the first
place.

The AI Fluency Framework, developed by Rick Dakan, Joseph Feller and Anthropic,
gives that question its own competency, **Diligence**: taking responsibility for
what we do with AI and how we do it, or, in the fuller words of the framework's
glossary, using AI responsibly and ethically, which includes making thoughtful
choices about AI systems and interactions, maintaining transparency and taking
accountability for AI-assisted work. Description and Discernment live inside the
conversation, in the back and forth between your words and the AI's answers,
whereas Diligence lives mostly outside it, in the choices you make before you
open the tool and in what you do with the result once you close it, which is
also why, as we will see, it is the one competency that no chat log can measure.

## The branch, up close

<figure class="diagram fluency-map fluency-map--main">
  <a href="/img/ai-fluency/diligence-map.en.svg">
    <picture>
      <source media="(max-width: 1099px)" srcset="/img/ai-fluency/diligence-map-narrow.en.svg">
      <img src="/img/ai-fluency/diligence-map.en.svg" width="1200" height="770" loading="lazy"
        alt="Mind map of Diligence, the fourth competency of the AI Fluency Framework: owning what you do with AI, and how you do it. Three branches. Creation diligence, which AI systems you use and how you use them, with the questions: is this tool allowed here, what am I sharing with it, is it fit for this job. Transparency diligence, honest about AI's role with everyone who needs to know, with the questions: who needs to know, what did AI do and what did I, what are the norms here. Deployment diligence, verifying and vouching for what you use or share, with the questions: can I explain every line, would I sign it, what if it fails.">
    </picture>
  </a>
  <figcaption>Based on the AI Fluency Framework © 2025 Rick Dakan, Joseph Feller and Anthropic, CC BY-NC-SA 4.0. The skills are the framework's and the one-line summaries condense its definitions; the questions around them are my reading. Shared under the same license. Tap or click to open it full size.</figcaption>
</figure>

Unlike the last two episodes, this map does not split along product, process
and performance. Its three branches follow the life of a piece of AI-assisted
work instead, from the tool you choose to create it, through what you tell
others about how it was made, to the moment you put it in front of the people
who will rely on it. The framework's course on the subject describes the three
as how you choose and engage with AI systems, how you communicate AI's role to
others and how you take ownership of what you produce and share, and it adds a
remark that runs through the whole competency, that different contexts have
different norms. As before, the questions around each skill are mine, the ones
I would want a developer to ask on a Monday morning like this one.

## Creation diligence: the right tool, used the right way

**Creation diligence** is being thoughtful about which AI systems you use and how
you interact with them, and in the coupon story it began days before Monday,
without much ceremony. On Thursday evening, tired and in a hurry, you were about
to paste last year's Black Friday orders into the chat to give the AI realistic
test cases, a spreadsheet export with real names, real email addresses and real
purchase histories, and you stopped because the assistant open in that tab was a
personal account, not the one your company approved for its code and its
customers' data. You switched to the approved assistant, asked it to invent a
few hundred plausible customers instead, and kept the payment keys out of the
prompt altogether, which cost you five minutes and left nothing in a tool you
had no agreement with.

Creation diligence is not only about privacy, though. Episode 2 asked what the
tool could and could not see, which was a question about its abilities, and the
same branch asks a second question about its fitness for the job, since some
tools are allowed for code and not for contracts, some keep your conversations to
improve their models and some do not, and some are perfectly good at writing a
function and a poor choice for deciding a pricing rule. None of these answers is
universal, which is exactly the course's point about different contexts having
different norms, and the diligent habit is simply to know the norms of the place
you are working in before you type, rather than finding out afterwards.

## Transparency diligence: who needs to know

**Transparency diligence** is being honest about AI's role in your work with
everyone who needs to know, and the phrase that matters is the last one, because
it is neither a confession to the whole world nor a label stamped on every line.
On Monday the people who need to know are the colleague who reviews the pull
request and, through the pull request, whoever reads it later, so the
description says plainly that the AI wrote most of the code and the first set of
tests, that you rewrote the tests for guest checkout and for a change of payment
method yourself, and which parts you checked by hand. It reads like any other
note about how a change was made, and it is just as useful.

The reason it matters goes back to Friday. The fourteen green tests were all
written by the AI from the same wrong assumption, so a reviewer who knows that
the code and its tests came from one author reads the tests with a different eye,
looking for the assumption they share rather than counting how many pass. Hiding
the AI's role would not make the code any better; it would only take that extra
care away from the person best placed to give it. The norms vary, again, since
some teams ask for a note in every pull request, some clients put it in the
contract and some schools have rules of their own, but the question on the map,
what the AI did and what you did, has an answer in every one of them, and the
diligent habit is to give it to whoever relies on the work.

## Deployment diligence: your name on the merge

**Deployment diligence** is taking responsibility for verifying and vouching for
the outputs you use or share, and it is the branch that turns the last four
episodes into a signature. Verifying is what Friday was about, so by Monday most
of it is done, but vouching is a different act, because when you press merge the
coupon stops being the AI's draft and becomes your change, and if a customer gets
two discounts on Black Friday, "the AI wrote it" is not an answer the finance
team, the customer or your own conscience will accept. So before pressing the
button you walk the customer's path one last time and make sure you can explain
every line that touches the price, which is a fair test of whether you are
vouching for the code or merely forwarding it.

Vouching also means thinking past the merge, to what the change will do once
real people meet it. The coupon goes live behind a switch you can turn off
without a new release, an alert fires if two discounts ever meet in one order,
and you keep an eye on the first hour of orders, not because you expect it to
fail but because you are the one who answers if it does. None of this is new to
anyone who has shipped software, which is the quiet point of the branch: working
with AI does not lower the bar for what you put your name to, it only makes it
easier to forget that the name on it is yours.

## Before you press merge

<figure class="diagram fluency-map fluency-map--split">
  <a href="/img/ai-fluency/diligence-monday.en.svg">
    <img src="/img/ai-fluency/diligence-monday.en.svg" width="400" height="683" loading="lazy"
      alt="Monday, 9 a.m.: the second round passed review, and the merge button is waiting. Before you press merge, four checks. Creation: the payment code went only to the assistant your company approved, and the tests use made-up customers, never real ones. Transparency: the pull request says the AI wrote most of the code and the first tests, and which tests you wrote yourself. Deployment: you walk the customer's path once more and can explain every line that touches the price. Deployment: it goes live behind a switch you can turn off, with an alert if two discounts ever meet in one order.">
  </a>
  <figcaption>An example; the tags are my reading of the framework's three Diligence skills, AI Fluency Framework, CC BY-NC-SA 4.0.</figcaption>
</figure>

Put the three skills together and the Monday morning looks like the figure, four
checks that take less time than the coffee and that each belong to one branch of
the map. One of them was settled on Thursday, when you chose the tool and kept the
real customers out of it, one is a paragraph in the pull request, and two are
about the moment the code meets its first customer. None of them would show up
in a conversation with the AI, which brings us to the most interesting thing the
research has to say about this competency.

## What the research cannot see

<figure class="diagram fluency-map fluency-map--split">
  <a href="/img/ai-fluency/diligence-unseen.en.svg">
    <img src="/img/ai-fluency/diligence-unseen.en.svg" width="400" height="636" loading="lazy"
      alt="What the research cannot see: the 24 behaviours of the framework, as the AI Fluency Index counts them. 11 visible in the conversation, shown as filled dots. 13 happen outside it, shown as hollow dots. Two of them, in the Index's own words: being honest about AI's role in work; considering the consequences of sharing AI-generated output. The Index calls these arguably some of the most consequential dimensions of AI fluency.">
  </a>
  <figcaption>Source: The AI Fluency Index, Anthropic, February 2026; the quotes are its own. Reading the hidden 13 as Diligence's territory is mine.</figcaption>
</figure>

The last two episodes leaned on Anthropic's AI Fluency Index, the study published
in February 2026 that classified fluency behaviours in 9,830 conversations on
Claude.ai, and this episode cannot, for a reason the study states openly. The
framework, it says, defines 24 specific behaviours of safe and effective
collaboration with AI, and only 11 of them are directly observable in a
conversation; the other 13, including things like being honest about AI's role
in work or considering the consequences of sharing AI-generated output, happen
outside the chat, so they are much harder to track. The study's limitations
section is even plainer, noting that all behaviours related to the responsible
and ethical use of AI outputs occur outside the conversations and are not
captured.

The Index never uses the word Diligence, so the link is my reading, but its two
examples are almost word for word the framework's definitions of transparency
and deployment diligence, and the conclusion is hard to avoid: the competency
this episode is about is the one the best available data cannot see. The
authors do not treat that as a footnote. They call those unobservable behaviours
arguably some of the most consequential dimensions of AI fluency, and they plan
to study them with qualitative methods in future work, which is a researcher's
way of saying that what happens after the chat may matter more than anything in
it. For the rest of us it means something simpler, that nobody will measure your
diligence for you, so the only person who can check it on Monday morning is the
one about to press merge.

## The loop that closes on Monday

<figure class="diagram fluency-map fluency-map--split">
  <a href="/img/ai-fluency/diligence-loop.en.svg">
    <img src="/img/ai-fluency/diligence-loop.en.svg" width="400" height="578" loading="lazy"
      alt="The other loop, on Monday: four steps on a ring. Delegate, decide what AI does; AI works, code and first tests; own it, sign, tell, watch; learn, keep the money rules next time. In the middle: you answer for what goes live.">
  </a>
  <figcaption>The Delegation–Diligence loop is from the AI Fluency course material, CC BY-NC-SA 4.0. The steps are an example.</figcaption>
</figure>

Episode 1 drew two loops on the map, and the last two episodes walked the first
one, Description and Discernment, the moment-to-moment craft of working with an
AI. The second loop joins Delegation and Diligence, and the framework's teaching
material describes it as the loop for strategic and ethical decision-making about
AI use, which is a larger and slower circle than the first: it starts with the
decision of episode 2, what to hand over and what to keep, and closes with the
responsibility of this one, owning what came of that decision. What closes it is
what you learn on Monday. Next time a change touches prices, you will probably
keep the rule and its tests for money in your own hands from the start and hand
over the plumbing around them, which is a better delegation than Thursday's, and
it came from taking responsibility for this one.

## The whole map, one last time

<figure class="diagram fluency-map fluency-map--main">
  <a href="/img/ai-fluency/fluency-map.en.svg">
    <picture>
      <source media="(max-width: 1099px)" srcset="/img/ai-fluency/fluency-map-narrow.en.svg">
      <img src="/img/ai-fluency/fluency-map.en.svg" width="1200" height="860" loading="lazy"
        alt="Mind map of the AI Fluency Framework. In the centre, AI Fluency. Four branches: Delegation, with problem awareness, platform awareness and task delegation; Description, with product, process and performance description; Discernment, with product, process and performance discernment; Diligence, with creation, transparency and deployment diligence. A dashed loop joins Delegation and Diligence, labelled: decide what to hand over, and own the result. A second dashed loop joins Description and Discernment, labelled: describe, judge the answer, describe better.">
    </picture>
  </a>
  <figcaption>The map from episode 1. Based on the AI Fluency Framework © 2025 Rick Dakan, Joseph Feller and Anthropic, CC BY-NC-SA 4.0, and shared under the same license. Tap or click to open it full size.</figcaption>
</figure>

With the last branch walked, the map from the first episode can be read as one
long weekend. On Thursday evening, before typing anything, you decided what the
AI would do and what you would keep, which was Delegation; you then said what you
wanted back, how the AI should work and how it should behave with you, which was
Description; on Friday morning you held the tidy answer up against what you knew
and found the four problems it was hiding, which was Discernment; and on Monday
you chose to put your name to the result, knowing which tool made it, saying so
to the people who needed to know and standing behind it once it went live, which
was Diligence. The same weekend could have been a contract, a market report or a
lesson plan, and the four competencies would have worked in the same order and
with the same two loops.

What the framework offers, in the end, is not a set of prompting tricks that the
next model will make obsolete, but a description of the habits that make the
work good whichever model you happen to be using. The last episode quoted the
Index's authors saying that, as AI gets better at producing polished outputs, the
ability to evaluate them becomes more valuable rather than less, and I would add
that the same is true of the willingness to answer for them. Thank you for
walking the map with me, one branch at a time.

*Sources: Anthropic's [AI Fluency Framework](https://www-cdn.anthropic.com/b383cf6baddbfc72fdf8b0ed533a518e2872d531.pdf)
and [Key Terminology Cheat Sheet](https://www-cdn.anthropic.com/4396730ed190e691a3712cf2fd6bfe35509deca2.pdf),
© 2025 Rick Dakan, Joseph Feller and Anthropic, CC BY-NC-SA 4.0; the courses
[AI Fluency: Framework & Foundations](https://www.coursera.org/learn/ai-fluency-framework-foundations)
and [Teaching AI Fluency](https://www.coursera.org/learn/teaching-ai-fluency);
and [The AI Fluency Index](https://www.anthropic.com/research/AI-fluency-index)
(Swanson, Bent, Ludwig, Dakan and Feller, February 2026). This article is an
independent explainer, not an Anthropic publication.*
