---
title: "Critical thinking in daily agentic workflows"
date: 2026-12-05
categories: ["devops"]
tags: ["ai", "devops"]
dek: "How we maintain critical thinking in AI workflow nowadays."
---****

Intro 

What is this post about?
Why does this matter?


Body

What actions did the author mentione on X to maintain critical thinking?
What do I think about these actions?
How about my actions?


Conclusion

Confirm why critical thinking is more important nowadays.

INTRO

I came across this post on X:

https://x.com/addyosmani/status/2117512471930167377 

Two years ago, when I started to adapt AI more into my day-to-day work, I had a similar thought: "Critical thinking might become more important than ever."

I used to do the grunt work and then evaluate our own output. 

Now most of the time, I need to see the big picture, understand the final goal and work with AI agents toward that goal.

The work seems to reach a higher level and I'm like an AI agent manager. As a result, I'm accountable for my subordinates' outputs and therefore, I need to have critical thinking to judge and ensure the quality of the final result. 

In this post, I want to talk about what Osmani shared in this post and also share my own experience.

BODY

When talking about a concept, I usually look for its definition and I found [this one from Monash University](https://www.monash.edu/student-academic-success/sharpen-your-thinking/what-is-critical-thinking) closest to my experience:


```
Critical thinking is a kind of thinking in which you question, analyse, interpret, evaluate and make a judgement about what you read, hear, say, or write. 
```

In AI workflows, there are several cases where we need to think critically:

- AI can provide wrong answers confidently: hallucination, misleading inference, out-of-date memory, etc.
- AI agents perform read operations on confidential data or write operations on a sensitive database
- AI agents generate outputs not following defined rules

In all cases, as we still hold more organizational context and visibility on the big picture, we need to judge the output and make the final decision.



Most of us are not working in a world-changing company like Anthropic, so our AI token budget and development process is very much different:

- Less token -> Less agents/work done
- More attached to traditional SDLCs -> (Much) slower to rollout features

-> Osmani's suggested software development process is not applicable for everyone or companies.

My current DevOps's process:


How do we think critically in an agentic workflow?
- For a simple task: I usually know how the answer would look like.
- For a non-trivial task:
