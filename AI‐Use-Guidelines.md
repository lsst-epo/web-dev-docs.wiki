# EPO AI-Use Guidelines

This is a living document as the functionality of AI matures and grows.

## Why Have an AI-Use Guidelines?

`[Updated on November 13th, 2026]`

LLMs/agentic IDEs continue to spread throughout workflows across organizations and disciplines. It is possible to develop web applications and websites and deploying them using agentic workflows. Often times the solutions presented by LLMs are error-prone, inconsistent, generically designed, ignore best practices, and address symptoms rather than underlying issues.

Furthermore, reliance on an LLM for writing code for EPO's web products and services exposes EPO to the risk having no subject matter experts for the code being delivered to production. The creation of subject matter experts is a process that occurs naturally when a software developer spends time designing, iterating on, and deploying code to production. This process enables the developer to take ownership over the codebase for bug reports, production issues, and outages.

The reliance on LLM-generated code also increases technical debt - that is, code that is not easily extendable or modifiable and lacking the appropriate amount of software development principles rigor in its design - as bespoke pieces of code are lumped together. By many estimates, LLMs are capable of junior software engineer-level code quality and design, and the output should be treated with the same level of scrutiny. As such, it would be unwise to offload the bulk of our development efforts to an LLM. We should then not think of AI-use within our team as: "can an LLM do this for me?" Because the answer will most likely be: possibly, but what is lost by doing so? 

1. Code quality, and with it our ability to efficiently maintain our codebases, fix bugs quickly, and ensure new features do not break existing ones.
2. Lost opportunities at innovation, as LLMs do not excel at deriving novel ideas and rather thrive with consistent oversight and direction. 
3. And to be frank, and perhaps the most crucial: Job satisfaction. We all know why we're here, and it's because we choose to be here, we like what we do and why we do it, as long as _we_ are trusted to do it to the best of _our_ ability.

## Acceptable Use Cases for AI in EPO Software Development

That being said, we cannot ignore the fact that LLMs provide immense utility in some aspects of software design, legacy code maintenance, bug troubleshooting, and general guidance. As such, the following AI-use is suggested, but not required:

### For bugs
1. Spend half approximately half the point estimate troubleshooting the issue on your own, documenting your findings. During this time feel free to use any LLM you are comfortable with in asking questions and receiving guidance without asking the LLM to parse the suspected problematic code.
2. If you are still unsure of next steps then you may start to ask the LLM to parse the suspected problematic code or the codebase, asking very pointed questions regarding the expected vs. actual behavior
3. You are likely to receive a large amount of suggested fixes, focus on the primary bug fix first and attempt the fixes suggested **with you writing the code, not the agent**
4. If you land on a fix a then commit and push this commit to your bug fix branch
5. Discuss implementing any other fixes or updates the LLM suggested with the technical lead
6. Apply the label `rah`, "received agentic help`, we can use this to track how often we as a team need to rely on an LLM to complete our work. Please be honest in your use of this tag, it will guide future team governance and processes.

### For the development of new features
1. LLMs can useful in the A&D phase by asking questions around best practices, sound software design, and dependency/framework version compatibility. Questions such as: "Is XYZ an antipattern for React/Next.js?" or "Does XYZ caching belong in Next.js, the API backend, or the cloud load balancer level?" or "Does this React hook/context provider/modularity make sense here?", etc. can lead to more maintainable and extensible code, but never use an LLM to write your A&D
2. During proof-of-concepting/active development you will often encounter unforeseen issues, an LLM can help unblock you and help you gain a deeper understanding of our frameworks and dependencies. Questions such as: "Why is Next.js's app router behaving in XYZ way?" or "The styling in my CSS module isn't making it to the DOM, what are some reasons for this?" or "I'm seeing this React/Next.js error in the browser in dev mode, what are some common reasons for seeing this error?".
3. Before creating your PR, it's okay to ask an LLM to review your code, as long as you isolate the review scope to the affected files, services, and components. As a reviewer, do not use an LLM to review the code - always put your eyes on the code and ensure you understand it.

### For documentation
As mentioned above, **never** use an LLM to write your A&D, or to review another devs A&D. You may use an LLM to write documentation for the broader team, but do not use it to write a `README.md` in our application codebases.

### When is it okay for an LLM to write code?
**As a rule unless you hear otherwise with explicit permission: never let an LLM write your code, continue active development until the feature is complete and ready for review**

That being said, we have identified use-cases where it is desirable to use an LLM to handle the bulk of development:
1. Porting legacy code, as long as the port does not require the abstraction of a large number of components to our component library, a workflow that has proven problematic for many LLMs to successfully navigate
2. Upgrading frameworks to the next major version, this is often time consuming and the net benefit rarely outweighs the time cost
3. Upgrading our template, starter, and repos we use for Docker base images or to support other teams' development
4. Updating build tooling, CSS frameworks, CJS/MJS

But what if you asked an LLM a question and it gave you a code example that works? Don't just copy-and-paste it into your codebase, and do not "trick" the LLM into doing this for you. Do not proceed until you understand the code and if possible put the code "in your own words". 

Do not fall into this way of thinking: _"bUt An LlM/aGeNt OrChEsTrAtIon cAn dO tHiS iF wE tRaIn it to!"_ Cool. Aside from the acceptable use cases outlined above, tell me more about why you feel an AI/LLM can do your job.

The phrase "productivity multiplier" gets tossed around a lot these days in discussions about using AI to assist in software development. It certainly can be. We want to ensure that we do not churn out features faster than we can maintain them. Delivering X amount more features a month means nothing if we can't effectively troubleshoot an outage when it occurs (looking at you Microsoft). We also don't want to outpace our ideas. Why rush out a feature if it's not fully fleshed out? We don't want to rush things out just because we can - we don't want our end-users to test our code. That being said, within the acceptable use of these guidelines **do not sit idly by, and use an LLM to unblock you if you have to.**

## These guidelines are constantly evolving
The AI/LLM landscape is constantly evolving and so too must these guidelines. Ultimately, the discretion to change acceptable usage lies primarily with the technical lead, but also the CTO. 

If you would like to request changes to it you may do so:

1. Inform the technical lead of your desire to see a change to the AI-use guidelines
2. Trust that the technical lead will take it into consideration
3. The technical lead will let you know if your requested change will be implemented

## In Summary

In short, if you have doubts as to if you can use an AI/LLM to complete something for you ask Eric (technical lead).

Consequences for failing to adhere to these guidelines may include:
* Loss of privileges
* Disciplinary action potentially including employment termination

By being shown this page and acknowledging you have read and understand it you agree to abide by these guidelines. 