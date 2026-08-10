# EPO AI-Use Guidelines

This is a living document as the functionality of AI matures and grows.

## Why Have an AI-Use Guidelines?

`[Updated on August 10th, 2026]`

LLMs/agentic IDEs continue to spread throughout workflows across organizations and disciplines. It is possible to develop web applications and websites and deploying them using agentic workflows. Often times the solutions presented by LLMs are error-prone, inconsistent, generically designed, ignore best practices, and address symptoms rather than underlying issues.

Furthermore, reliance on an LLM for writing code for EPO's web products and services exposes EPO to the risk having no subject matter experts for the code being delivered to production. The creation of subject matter experts is a process that occurs naturally when a software developer spends time designing, iterating on, and deploying code to production. This process enables the developer to take ownership over the codebase for bug reports, production issues, and outages.

The reliance on LLM-generated code also increases technical debt - that is, code that is not easily extendable or modifiable and lacking the appropriate amount of software development principles rigor in its design - as bespoke pieces of code are lumped together.


## Acceptable Use Cases for AI in EPO Software Development

That being said, we cannot ignore the fact that LLMs provide immense utility in some aspects of software design, legacy code maintenance, bug troubleshooting, and general guidance. As such, the following AI-use is suggested, but not required:

For bugs:
1. Spend half approximately half the point estimate troubleshooting the issue on your own, documenting your findings. During this time feel free to use any LLM you are comfortable with in asking questions and receiving guidance without asking the LLM to parse the suspected problematic code.
2. If you are still unsure of next steps then you may start to ask the LLM to parse the suspected problematic code or the codebase, asking very pointed questions regarding the expected vs. actual behavior
3. You are likely to receive a large amount of suggested fixes, focus on the primary bug fix first and attempt the fixes suggested **with you writing the code, not the agent**
4. If you land on a fix a then commit and push this commit to your bug fix branch
5. Discuss implementing any other fixes or updates the LLM suggested with the technical lead
6. Apply the label `r.a.h`, "received agentic help`, we can use this to track how often we as a team need to rely on an LLM to complete our work. Please be honest in your use of this tag, it will guide future team governance and processes.

For the development of new features:
1. LLMs can useful in the A&D phase by asking questions around best practices, sound software design, and dependency/framework version compatibility. Questions such as: "Is XYZ an antipattern for React/Next.js?" or "Does XYZ caching belong in Next.js, the API backend, or the cloud load balancer level?" or "Does this React hook/context provider/modularity make sense here?", etc. can lead to more maintainable and extensible code.
2. During proof-of-concepting/active development you will often encounter unforeseen issues, an LLM can help unblock you and help you gain a deeper understanding of our frameworks and dependencies. Questions such as: "Why is Next.js's app router behaving in XYZ way?" or "The styling in my CSS module isn't making it to the DOM, what are some reasons for this?" or "I'm seeing this React/Next.js error in the browser in dev mode, what are some common reasons for seeing this error?".
3. Reminder to never let an LLM write your code, continue active development until the feature is complete and ready for review. If you'd like, before creating the PR you can ask the LLM to review your code to catch potential issues beforehand, but **this is no replacement for performing you own testing and manual verification that the code fix or feature update works as expected and that there are no regressions.**
4. As a reviewer, do not use an LLM to review the code - always put your eyes on the code and ensure you understand it. 

For legacy code maintenance and porting:

This is being actively explored as a use case for the developer group and more information on governance will come at a later date. Porting legacy code is a time-consuming and arduous process that could be optimized through LLM use, but it is unclear how effective any of the major LLMs would be at porting legacy code in such a way that follows our existing programming patterns, utilizes and extends our component and widget libraries, and delivers consistent functionality. It's possible that the developer group may use an LLM to get "most of the way there" on a legacy port and then complete the legacy port ourselves.  


## In Summary

In short, if you have doubts as to if you can use an AI/LLM to complete something for you ask Eric (technical lead).

Consequences for failing to adhere to these guidelines may include:
* Loss of privileges
* Disciplinary action potentially including employment termination

By being shown this page and acknowledging you have read and understand it you agree to abide by these guidelines. 