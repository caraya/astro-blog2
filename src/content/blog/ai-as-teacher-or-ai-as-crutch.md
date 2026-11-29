---
title: "AI as teacher or AI as crutch?"
date: 2026-12-30
tags:
  - AI
  - education
  - productivity
  - opinion
---

Whenever a new technology comes into play, it has the potential to either enhance our abilities or make us overly reliant on it. AI is no different; it can serve as a powerful teacher, guiding us to learn and grow, or it can become a crutch, leading to skill decay and dependency.

In this post, I'll explore the dual nature of AI and the tools and strategies that can help us prevent skill decay and maintain our independence while leveraging AI effectively.

## The overall problem

As we increasingly integrate AI into our workflows, we risk becoming overly dependent on it. This dependency can lead to skill decay, where our ability to perform tasks independently diminishes over time. The challenge lies in leveraging AI to enhance our capabilities without allowing it to replace our critical thinking and hands-on experience.

As Addy Osmani discusses in his post on [agentic skill decay](https://addyo.substack.com/p/agentic-skill-decay)

> Mastery still comes from doing the reps.
>
> Before agents, I got my reps as part of writing code: try different approaches out, debug what went wrong, review other’s code, read a lot. Agents can skip much of that work, so building your reps has to be deliberate.
>
> If I was new to the industry, I’d try to form a hypothesis before prompting. Ask “why” a lot, read the diffs, try to predict what might fail. Occasionally try to work through the problem myself manually.

Another interesting point in Osmani's discussion is that we normally ask AI to do something for us, not to do it and explain the process behind it. This approach can limit our learning opportunities, as we may miss out on understanding the reasoning and steps involved in completing the task.

> I’ve also talked to a few different AI labs. Many of the main players in AI right now are very focused on helping you accomplish an outcome or get an answer as quickly as possible, and they don’t necessarily help you in your education journey unless you’re specific about that being one of your goals. Like, there’s a difference in me saying, hey, help me build an app for scheduling, and, help me build an app for scheduling and teach me how to do it as we’re going, going one step to another. Most people don’t do the second one of those things. And part of it is not knowing that that is an option. Part of it is perhaps thinking, well, hey, these days there are all these velocity expectations and there’s this pressure to ship fast and just move on to the next thing. But I do think that in order to become better engineers, to continue having this expertise that improves our taste and our judgment, you do have to go out of your way to build up mastery.

Furthermore, Osmani argues that AI has removed learning opportunities from the process by focusing on task completion rather than the underlying learning:

> **When a task is finished, it doesn’t necessarily mean that you have learned something.** It just means that the task has been finished. You have to almost look out for those learning opportunities, or you can ask your agent to summarize as it’s building or at the very end: what are the key learnings from this that would help me as an intermediate developer, or as a junior developer, increase my knowledge base or improve how I think about problems? And you can keep doing that. You just have to be proactive about your learning journey.

## Getting the reps in

I also use my own experience as a guide. I first started working on web development (what is now called frontend) when there was no MDN or Stack Overflow, and the community was still figuring out best practices so there was a lot of trial and error involved.

We had to try things, see what worked and learn from what didn't. This hands-on experience is crucial for building deep expertise and applied judgment, which are essential for effectively leveraging AI without falling into the trap of skill decay.

And this is where *AI as a crutch* becomes problematic.

## Issues with prompts

The first version of *AI as a crutch* happens when we rely on prompts and AI-generated content without understanding the underlying concepts.

Prompts can be too vague. Separately, AI can provide complete solutions that allow us to finish a task without engaging with the material, potentially leaving us unable to understand, debug, or improve the resulting code.

Even if the AI provides a correct solution, we may not fully understand why it works or how to apply similar reasoning to other problems. This can hinder our ability to develop problem-solving skills and deepen our knowledge.

### Example: Prompts to generate websites

Let's consider this prompt:

> "Generate a complete website for a personal blog."

In this case, the AI might produce a fully functional website, but:

1. We don't know what framework, if any, the AI will use, how it will style the site, or how it will structure the result.
2. Because AI will generate the full website, we have fewer opportunities to practice building and structuring websites ourselves.
3. The site may not be accessible or follow best practices, and we may not understand the reasoning behind those decisions even if the AI gets them right.

## Moving to agents

Agents, unlike simple prompts, can take actions on our behalf and interact with the environment. While this can significantly boost productivity, it also introduces a new risk of skill decay, as we may become reliant on agents completing tasks without human input, reducing our engagement and understanding of the underlying processes.

### Example: Using agents to generate a website

For the same website task, an agent can select a framework, choose the styling, create the repository structure, and generate the initial content. Because it performs these steps directly in the environment, we may lose the opportunity to learn how the framework, design choices and project structure work together.

The agent can also run shell scripts to initialize the repository, install dependencies and build the site. As it takes over more of the setup and implementation, we have fewer chances to practice those tasks ourselves and may struggle to troubleshoot or modify the result.

The agent's final output depends on how we configure it. If we give it information about accessibility and web design best practices, the result is more likely to be accessible, but without that guidance it may not be accessible at all. Even when the result is accessible, we may not understand why the agent made those choices or how to reproduce them on another project.

## Mitigating skill decay

To prevent skill decay while using AI, we need to actively engage with the material and maintain a balance between automation and hands-on practice.

Some strategies to mitigate skill decay include:

### Keep a human in the loop

Even when we use AI to automate tasks, we should stay involved in the decision-making process. This helps us maintain oversight, prevent over-reliance on AI, and remain actively engaged with the work rather than passively depending on automation.

### Use AI as a tutor, not a replacement

We can use AI to explain concepts, provide hints, and guide our learning process. We can treat AI as a teaching assistant that helps us learn, rather than a tool that does all the work for us.

One strategy is to ask the AI to create a full architecture document outlining the design and process (what you did, how you did it and why you did it that way). This will give us a detailed process document we can read and use as a base for further questions and discussions.

### Treat AI-generated content the same as any other

We should hold AI-generated content to the same standards as any other content in our project or repository.

In [AI, make the website good](https://www.zachleat.com/web/ai-websites/), Zach Leatherman emphasizes caring about the quality of what we ship, regardless of the tools used to create it.

In software development, this means we should apply the same rigorous code reviews, testing, and validation processes to AI-generated code as we do to any other code, checking its quality, correctness, and maintainability. We can also use [adversarial code review](/adversarial-code-review/) and [adversarial testing](https://developers.google.com/machine-learning/guides/adv-testing) to identify potential issues and improve the robustness of the generated code.

When we review AI-generated code, we can take the opportunity to understand how it works and why the AI made its choices. We can trace the logic, ask questions about unfamiliar parts, and consider how we might solve the problem ourselves. This helps us turn the review into a learning opportunity rather than simply accepting the result.

We should participate in both testing and review, actively engaging with the AI-generated content to check its quality and correctness. This will also help us learn and internalize best practices, improving our skills and understanding over time.

### Working as partners

For prose or other content, we can apply the same critical review process. We should fact-check AI-generated text and check that it is coherent and aligns with our project's intended style and tone. We should treat it as we would any other contribution, maintaining high standards for quality and accuracy.

I keep a dedicated `content-editor` agent to assist with reviewing and refining content, helping me hold AI-generated material to the same standards as human-written content.

The agent uses a 5 category review framework to evaluate content, with specific questions for each category:

1. Correctness
2. Architecture
3. Readability
4. Code examples
5. Style and mechanics

Each category has a specific set of questions. We can find the full framework, including those questions, in the [content-editor agent](https://github.com/caraya/agent-skills/blob/main/coding/agents/content-editor/agent.md).

It also references the Google documentation style guide to ensure consistency and adherence to best practices in technical writing and the Chicago Manual of Style for situations where the Google style guide does not provide guidance.

The most interesting part, to me, is the output.  After it has completed evaluation it will provide a summary in this format:

```markdown
## Review Summary

**Verdict:** APPROVE | REQUEST CHANGES

**Overview:** [1-2 sentences summarizing the change and overall assessment]

### Critical Issues
- [File:line] [Description and recommended fix]

### Important Issues
- [File:line] [Description and recommended fix]

### Suggestions
- [File:line] [Description]

### What's Done Well
- [Positive observation — always include at least three]
```

There can be zero or more critical, important and suggestion findings in the review output. I choose to end in a positive note by highlighting what is done well in the content.

If we don't automate the process, we can work through these findings manually, reviewing each issue, making necessary corrections, and updating the content accordingly. We may also disagree with findings and explain why we believe a particular issue is not applicable or should be addressed differently. This creates an iterative review process that combines AI assistance with human judgment to improve the quality of the content.

## Conclusion

AI should accelerate understanding, not replace it. Whether we use a prompt or an agent, we should remain responsible for the decisions, reasoning, and quality of the result. By combining AI assistance with hands-on practice, critical review, and deliberate learning, we can benefit from faster execution without surrendering the judgment and experience needed to work independently.
