# Why Are You Afraid of AI?

## Background

Over the past few years, AI has advanced rapidly, and discussion about it has become increasingly intense. Some people welcome the intelligence AI brings, believing it can make life more convenient and fulfilling. Others take a radical stance, arguing that rapid AI development will replace humanity and deal society a devastating blow. Most people are relatively indifferent, seeing it as another technological transformation like others in human history.

A recent online video has brought renewed attention to these questions. It features an interview with Tao Lin, an Anthropic employee ([source 1](https://cellcog.ai/blog/anthropic-tao-lin-permanently-unemployable/), [source 2](https://x.com/PalisadeAI/status/2123484216587645104)). The full interview is available on [YouTube](https://www.youtube.com/watch?v=OPZCQk8jF-I) and runs for about an hour.

![](https://cdn.beekka.com/blogimg/asset/202612/bg2026120202.webp)

Tao Lin initially worked on automated alignment research and later moved to AI safety management, specifically preventing models from causing harm. His current work concerns safety guardrails: intercepting illegal requests sent to models, such as requests to develop biological weapons or carry out hacking attacks. His views are radical. He believes AI is extremely dangerous and that the danger could become reality very soon. That is why he has agreed to a public interview under his own name, urging people to pay attention. He says these are his personal views, but also notes that colleagues at Anthropic frequently discuss these issues and hold broadly similar views.

I have summarized Tao Lin's main arguments as follows:

- Superintelligence will arrive by 2027, and countries other than the United States and China will lose their voice. Decisions will be made by a tiny number of people who control AI, giving them enough power to upend ordinary people's lives.
- The most likely outcome is that everyone will lose their current job and need to move temporarily into another occupation. Eventually, however, employment will become impossible. People will need financial support from the state, with no realistic hope of finding work again.
- AI companies should substantially slow research, reducing its pace to roughly one quarter of the current level.
- AI will soon be able to defeat individuals. An AI agent may act as an opponent or a bully, something whose presence people experience as a real force in the world.
- A crucial milestone will be AI's ability to autonomously create an entirely new AI that is smarter than itself. If left unchecked beyond that point, it will eventually become more powerful than humanity. At that stage, humanity will truly need to control AI, but the period when it could still be stopped easily will have passed.
- OpenAI recently made, within a few days, advances in mathematical research roughly equivalent to those of the previous decade, and this acceleration has only just begun.
- Many people work on research at Anthropic because they believe it invests relatively more in safety, poses lower risks to the world, and is safer than other laboratories.

He describes reliance on Anthropic as a high-stakes bet. Trying to help Anthropic win would be reckless, because Anthropic would be only marginally safer than the alternatives.

## Analysis

Tao Lin's arguments are sharp and extreme. However, research by scholars around the world suggests that his more extreme conclusions are not necessarily supported by the available evidence on either timelines or technical capabilities. A 2026 empirical review by the International Labour Organization states clearly that **AI primarily reorganizes job tasks rather than eliminating entire occupations**. Workers redirect their efforts toward tasks that are harder to automate. This may be one of the most consistent findings in labor economics today.

In my view, the strongest current argument against AI replacing humanity is this: an occupation is not a fixed collection of tasks waiting to be emptied out. It is a dynamic structure sustained by **critical bottleneck tasks, accountability, verification costs, trust relationships, physical and social interaction, and changing needs**. AI can take over large numbers of routine tasks. But as long as people are still needed to make decisions, provide a backstop, accept responsibility, verify results, handle exceptions, and build trust, occupations will change shape rather than disappear entirely.

## What to Do

Although many of Tao Lin's ideas are overly radical, several of his concerns remain worth taking seriously. AI can have negative effects on people and can even compete directly with them for work. How can we counter those effects today? I believe the central capability is this: **do not train yourself to be someone who waits to be trained. Become early a person who can define problems, direct AI, and take responsibility for outcomes.** In computer science, that means: **do not train yourself to be a programmer who waits to be trained. Become early an engineer who can define problems, direct AI, and take responsibility for outcomes.** The following are my views on the abilities most worth developing in our field.

### Treat Judgment as Your First Skill, Not Coding

A 2026 analysis in ACM's *Communications*, citing the Software Engineering Institute at Carnegie Mellon University, draws a clear distinction: **a coder works within boundaries defined by other people, such as a Jira ticket or a detailed design; a software engineer works in ambiguous territory, discovering and creating those boundaries**. The implication is obvious: the former is more likely to be affected or even replaced by AI.

This aligns with Sequoia Capital's 2026 assessment that programmers' core abilities will shift toward **architecture design, business abstraction, AI governance, and code review**. Anthropic's report likewise suggests that programmers who can only write code will be eliminated, while those with architectural and strategic decision-making abilities will be more competitive.

The next time you receive a requirement or course project, do not open an editor or ask AI to generate code immediately. Use half a page to answer four questions: **What is the goal? What is explicitly out of scope? What are the acceptance criteria? What are the consequences if this fails?** After completing a module, write a short architecture decision record, or ADR: What constraints existed at the time? Which alternatives did you consider? Why did you choose this one? These actions produce no code, but they train the thing AI is currently worst at and finds hardest to replace: **making defensible trade-offs with incomplete information**.

In short, do not rely excessively on AI for everything, especially judgment.

### Choose a Deep Domain Early and Let AI's General Abilities Work for You

One assessment deserves serious attention: **the stronger AI's general abilities become, the more valuable specific domain context is**. A person who merely "does backend work" will increasingly face a different situation from someone who has gone deep into payment clearing and settlement, risk control, supply chains, or data platforms. AI can increasingly perform the former person's work. The latter person possesses business rules, domain models, and lessons learned through failure: context AI does not have.

For undergraduates, this does not mean choosing a lifelong specialization immediately. It means **deliberately going one step deeper into a concrete scenario during coursework and internships**. Build foundations and experiment boldly in your first year, anchor yourself in a direction and produce a complete project in your second, and pursue an internship in your third. By your second or third year, begin narrowing the breadth of your exploration instead of remaining at the level of "learning a little of everything."

### Treat AI as a Junior Employee You Must Manage, Not a Tool That Does Your Homework

This is one of the most easily overlooked changes affecting entry-level work. Microsoft executives discussing the development of junior staff in the AI era have noted that **junior developers who lack judgment and contextual understanding can find AI a drag**, because they struggle to guide, verify, and integrate its output effectively. In other words, AI does not automatically give judgment to someone who lacks it. It is more likely to widen the gap **between people who already have judgment and people who do not**.

A 2026 analysis in *Science* supports this point. Junior developers often insert AI-generated code into a project as a "tentative solution" and stop once it runs. This workflow produces false positives: the code works in isolation but fails when confronted with real complexity and technical debt.

Whenever you use AI to generate something, complete a **generate, deeply review, reflect** loop. Do not merely ask whether it runs. Ask: Under what conditions will this code have bugs? Is its error handling sound? Does its interface design leave room for future changes? **The ability to verify AI output depends precisely on those seemingly outdated fundamentals**: debugging, test design, performance analysis, code review, databases, and concurrency. The stronger AI becomes, the less you can afford to skip these foundations, because they are what allow you to exercise judgment.

### Build a Portfolio from Real Projects, Not a Demo That Runs Once

The IEEE Computer Society offers practical advice for early-career professionals: **build two or three AI projects that real users can use**, such as a chatbot, a RAG application, or an automation tool, rather than a demonstration that has "only run successfully once." The gap between "actually usable" and "demo" is where you train engineering judgment, deployment, error handling, user experience, and iterative improvement. These are precisely the parts AI cannot complete for you.

If you do not yet have internship experience, **contributing to AI-related open-source projects is a high-value place to start**. Begin by fixing documentation, adding tests, and reproducing issues, then gradually move into code contributions. Along the way, you will directly encounter real coding standards, review processes, and collaboration constraints. **As AI-generated code becomes cheaper, being able to contribute reliably within a constrained real system is itself rare experience**.

### Engage with Safety and Alignment Early

As discussed above, alignment cannot be assumed reliable, and judgment and responsibility cannot be outsourced to AI. Technical literature provides substantial support for this position. For computer science students, this is not only a career option for those who may eventually work in safety. It should also be **engineering literacy**.

Alumni discussions organized by CCF specifically note that, as intelligent technologies spread, **the strategic importance of cybersecurity continues to rise. It is no longer an additional cost, but a foundational part of operating digital systems**. You do not need to become an alignment researcher now. At minimum, use coursework or independent study to understand where AI systems fail, how to design evaluations that uncover those failures, and where human oversight should intervene. **Being able to recognize when an AI system should not be trusted** will be a foundational ability in many future engineering roles.

### Finally, Take Fundamentals Seriously, but Do So Strategically

Earlier I said that "coding is depreciating." That direction has support, but it needs one clarification: **what is depreciating is not the ability to understand how code runs, but the labor of translating something already understood into syntax**. As AI takes over most of that translation, the ability to **read code, debug failures, and understand how systems behave under real constraints** becomes even more important, because it is the only basis on which you can audit AI output and exercise judgment.

So do not skip the "hard" subjects, such as algorithms, data structures, operating systems, and networks, just because AI can write code. Their role is shifting from **helping you produce something by hand** to **helping you determine whether what AI produces is trustworthy**. The relative value of those two functions has changed, but the latter has become more concentrated and more important.

## Conclusion

Fear of AI is understandable, but it is more useful to turn that fear into judgment and responsibility. AI can replace much of the "how." What to do, why to do it, and who takes responsibility still require human decisions.
