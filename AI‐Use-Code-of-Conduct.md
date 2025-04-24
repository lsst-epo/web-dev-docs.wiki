# EPO AI-Use Code of Conduct

This is a living document as the functionality of AI matures and grows.

## Why Have an AI-Use Code of Conduct?

[This article summarizes it nicely (warning: adult language)](https://www.kushcreates.com/blogs/why-vibe-coding-makes-me-want-to-throw-up)

We are at unprecedented moment in software development where it is possible to generate small snippets of code in a variety of programming languages, and at times entire files of either code scripts or software configurations, using LLMs like ChatGPT. Often times the solutions presented by LLMs are error-prone, inconsistent, and/or non-functional.

Furthermore, reliance on an LLM for writing code for EPO's web products and services exposes EPO to the risk having no subject matter experts for the code being delivered to production. The creation of subject matter experts is a process that occurs naturally when a software developer spends time designing, iterating on, and deploying code to production. This process enables the developer to take ownership over the codebase for bug reports, production issues, and outages.

The reliance on LLM-generated code also increases technical debt - that is, code that is not easily extendable or modifiable and lacking the appropriate amount of software development principles rigor in its design - as bespoke pieces of code are lumped together.

In general, failures often occur at the juncture where software component meets software component or infrastructure, and even more so with LLM-generated code. Of particular note on this topic: It is currently impossible - without greatly exposing ourselves to bad actors - to ask an LLM to review architecture when asking it to create a piece of code or fix a bug at the intersection of infrastructure and code _and so this must never be done by anyone on the EPO team._

## Acceptable Use Cases for AI in EPO Software Development

That being said, the EPO developer group recognizes that there are use cases where an LLM-assisted discovery research or debugging can prove fruitful. This page is a treatise on how the EPO developer group agrees to use or not use LLMs depending on the use case.

**Here are some examples of acceptable use of AI/LLM-assisted software development:**
* Determining if something is technically possible
* Expediting discovery and research into compatibility, feasibility, and assessing if a dependency will have long-term support
* Asking for starting points for assessing a bug for third-party software/dependencies
* Asking for clarification on a programming language or dependency package
* Writing boilerplate tests - as long as you verify that the provided tests are useful and effective
* Asking for advice on how to get out of a Git rebase or merge bind (take notes so it doesn't happen again, or at least for _awhile_)
* ...

**Here are some examples of _unacceptable_ use of AI/LLM-assisted software development:**
* Asking an AI/LLM to review code for you as part of a PR when you are added as a reviewer
* Asking an AI/LLM to fix a bug or provide a bug fix for in-house code
* Submitting any code for review/deployment that has been generated via AI/LLM, except for boilerplate code
  * For the purposes of this CoC, boilerplate can be defined as: function, class, and method signatures, stubbed comments, null or default return statements
* Asking an AI/LLM to write an analysis and design document, research findings, etc. when you are tasked with researching a topic
* Using an AI/LLM to complete any task that falls in line with your job description aside from the `acceptable use` bullet points above
* Copying/pasting or including embargoed Rubin data, or data subject to data rights in an AI/LLM prompt

## In Summary

In short, if you have doubts as to if you can use an AI/LLM to complete something for you the answer is likely "no", but ask Eric (technical lead) if you are in doubt.

Consequences for failing to adhere to this code of conduct may include:
* Loss of privileges
* Disciplinary action potentially including employment termination

By being shown this page and acknowledging you have read and understand it you agree to abide by this code of conduct. 