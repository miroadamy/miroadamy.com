---
title: The Scarce Resource Is Attention
date: '2026-12-18 14:40:00 +01:00'
type: post
author: Miro Adamy
categories:
- general
tags:
- wikipedia
- wikimedia
- ai
- translation
---



On 17 December 2026 I joined my first CEE Catch Up, an online meeting series for Wikimedia communities in Central and Eastern Europe. The topic was *Responsible AI*. There were four speakers and somewhere between sixteen and nineteen people on the call, which is small enough that people said what they actually think.

I edit Slovak Wikipedia, and I use AI heavily in that work: I translate articles with a language model and check every source before anything is published. So I came with a stake in the question. More on how I work further down.

## The rule that may not last

Anton Protsiuk runs programs at Wikimedia Ukraine and is an administrator on Ukrainian Wikipedia. His organisation has, in his words, "largely embraced AI" for its own work: translating posts, turning spreadsheets into wiki markup, and writing software. Volunteers there used AI to build a review tool for article contests and a filter that pre-screens photo-contest entries for blur, people and duplicates.

The more interesting half of his talk was about the encyclopedia itself. Ukrainian Wikipedia, like English Wikipedia, does not accept encyclopedic text generated from scratch by a language model. Anton put a question mark over that rule. His slide said the capacities of frontier models make him "rethink whether the rule … is still relevant", that such models "used smartly and with sufficient human overview" can write good articles from public sources, and that experienced authors of good and featured articles already rely on AI "much more than the policy allows formally".

He named the risk as well: the human overview may simply not happen, and AI text tends to be wrong in ways that are hard to notice, where an uninformed person is usually wrong in ways that are easy to notice. His proposal was to replace the ban with disclosure of the model, the prompts and the review process. In the discussion he went further and argued that the best models already write better than most editors do.

Not everyone is moving that way. According to a comment in the chat, Polish Wikipedia has just adopted a policy under which articles cannot be written with AI.

I support the rule that prohibits AI-generated articles, and not because I distrust the models. I distrust how people use the free ones. Same as Anton, I think the best models will produce better text from publicly accessible sources than most of the new contributions I see on my Wikipedia patrol. For me that means models like Claude Fable and Opus. But these models are not free, and you must know how to steer them: you need a good harness, a good prompt and a good process, and almost nobody does that. The free models that OpenAI and Google give you in the browser are not in the same league. They are improving too, so the output will get less and less problematic. How quickly, I find very hard to estimate.

I expect the rule to be softened in the way Anton suggested, or backed by automated tools that review articles bearing the marks of LLM authorship.

## Generating is easy, reliability is not

Marios Magioladitis, president of the Wikimedia user group in Greece and a teacher, started from a question his students asked: why use Wikidata when we have ChatGPT? His answer was that Wikipedia and Wikidata matter more now, because they offer what a chatbot does not: claims you can check against sources, information you can trace, queries you can repeat, and a community that takes responsibility for editorial decisions.

One line from his slides stayed with me: "Generating an answer is easy. Establishing its reliability remains a challenge." And one question: if everyone consumes AI answers and nobody contributes to the underlying knowledge, where will future AI systems get reliable information?

He also showed a classroom exercise I intend to borrow. Pick a sentence with a footnote, open the source, and find the passage that supports every part of the sentence.

## How I use AI myself

That exercise is, more or less, what my own process does for every footnote.

I have built a Claude-driven pipeline that takes a source article in one of the languages I translate from. Mostly that is English, but I also do German and Spanish, and as a part of my learning I have slowly started with Italian. I can also proudly announce my first edits on Hungarian Wikipedia. There I limit myself to fixing facts like names, because the more complex structures of the language are not quite there for me yet.

The important part is that the pipeline runs in several passes. The first pass translates and produces a draft written directly in wiki markup, with a lot of comments and decision points left for me. The second pass checks the references: that every source still exists, that it can be read, and that it supports the statement in the article. The model then writes a summary that points me to the source article and makes me review and decide on every statement it could not support.

My rule for those is simple. If the source no longer exists, the passage does not make it into the translation. Occasionally a reference in the original article is gone and not even the Wayback Machine (web.archive.org) has captured it in a usable form. If a source cannot be checked by the model because the site blocks bots or sits behind a paywall, I get a list, open those myself and decide. I prefer to err on the conservative side.

The final pass checks whether the source article changed while I was working. Then I create the article on Slovak Wikipedia, do the final proofread and publish. Working in several separate sessions significantly reduces the chance of hallucination, and the repeated checks catch most of what a single pass misses.

It gives me some satisfaction that a translation done this way may end up better sourced than the original. Every reference has been checked twice, once by the model and once by me, and I don't think anybody is doing the same on the source article.

I also use the model for grammar. Yes, I need a grammar check even when I write in Slovak. After decades of writing "computer Slovak" (*pocitacova slovencina*, without diacritics) I became blind to those mistakes, not to speak of capitalization rules or 'y' versus 'i'. Claude's Slovak is better than mine on all of these. In my reading years I read about twice as many Czech books as Slovak ones, and without knowing it I often use constructions that are bohemisms, or not quite right by the official norm of the Jazykovedný ústav Ľudovíta Štúra.

I'm toying with the idea of open sourcing this, or writing a longer dedicated post about it, but no promises.

## The queue is the problem

Asaf Bartov of the Wikimedia Foundation reported from a conference of administrators and other volunteers with extended rights, held in Porto a few days earlier. His summary of the AI discussion there had three points. AI is here to stay and is used very actively by bad actors and by uninformed ones. The backlogs that need careful human attention, such as article drafts and unblock requests, keep growing, and the people who work them are close to burnout. So the room largely agreed that Wikipedia needs *more* AI tooling, aimed at triage.

The reason is an asymmetry. It has become much easier to submit a request that looks valid, and it is exactly as hard as before to assess one. Human attention is the scarce resource.

The good news is that a small language community like the Slovak one does not have the problem on the same scale as English Wikipedia. Fewer articles and fewer readers mean less vandalism and shorter queues. The bad news is that the community is smaller too, and smaller than it should be. As I write this, Slovak Wikipedia has about 263,000 articles and 1,160 active editors; Czech Wikipedia has 605,000 and about 4,580. That is 43 percent of the articles and 25 percent of the people.

## What the room thought

The organisers ran a few live polls. Asked which uses of generative AI are acceptable on Wikipedia, people answered mostly *translation* and *proofreading*, then source checking and vandalism detection. Asked for their biggest concern, the two largest answers were *hallucinations* and *readership drop*. Asked what communities should prioritise, one answer summed it up: "be fast but keep values".

Only seven to ten people answered each poll, so read that as the mood of one call, not as an official position of anybody.

## Signals, not verdicts

The talk I found most useful was the last one. Sucheta Salgaonkar leads AI and machine learning product work at the Wikimedia Foundation, and she described what the Foundation is building to reduce the review burden.

The principle is that tools should produce signals and people should make decisions. A signal can be "this text was probably pasted from a chatbot" or "this claim does not seem to be supported by its source". Neither is a verdict.

One such tool is already live. Since 24 September 2026, Wikipedia has LLM Paste Check: when someone pastes chatbot output into the visual editor, the editor recognises it and asks, before the edit is saved, whether the person wants to keep or remove the text. It works from metadata that chatbots leave in the clipboard, and the edit is tagged so reviewers can see it. The target is the newcomer acting in good faith who does not know the rules, and I think that is the right target. Most bad AI contributions I see come from people who did not know better.

She also mentioned AI-text detectors such as Pangram, a volunteer-built script that checks whether a cited source supports the claim it is attached to, and research inside the Foundation on an explainable detector of low-quality AI content. That research currently estimates that around ten percent of new English Wikipedia articles each month show strong signs of it.

The Foundation is looking for volunteers for pilots of these tools. I am going to write to her. Most of this work is being done in English, and I think small "exotic" languages like Slovak can give the Foundation important feedback when it comes to testing these tools.

## Links

- Event page: <https://meta.wikimedia.org/wiki/Event:CEE_Catch_Up:_Responsible_AI>
- LLM Paste Check: <https://www.mediawiki.org/wiki/Edit_check/LLM_Paste_Check>
- AI Source Verifier (user script): <https://en.wikipedia.org/wiki/User:Alaexis/AI_Source_Verification>
- Foundation research on detecting low-quality AI content: <https://phabricator.wikimedia.org/T437939>
- Users with Extended Rights Conference 2026: <https://meta.wikimedia.org/wiki/Users_with_Extended_Rights_Conference_2026>
- CEE Catch Up series: <https://meta.wikimedia.org/wiki/Wikimedia_CEE_Hub/Catch_up>
