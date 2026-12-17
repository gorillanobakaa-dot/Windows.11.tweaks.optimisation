# Gorilla Open Source Philosophy
### A Manifesto for Radical Transparency, Universal Access, and the End of Knowledge Gatekeeping

---

> *"The gorilla does not ask permission to use its full strength.  
> Neither should any human being when seeking knowledge."*

---

## What This Document Is

This is a living reference document  -  a manifesto and a methodology  -  written so that its author does not have to re-explain the same foundational ideas at the start of every conversation, collaboration, or project review.

It is written for **everyone**: the developer reading the source code, the layperson trying to understand what was built and why, the AI assistant being asked to help, and the human reviewer checking whether any of this raises a flag. You are all equally welcome here, and this document is designed so that none of you needs to translate it for the other.

That, in itself, is the point.

---

## Part One: The Problem With Open Source As It Currently Exists

Open source software changed the world. The philosophy behind it  -  that knowledge, code, and tools should be freely available and not locked behind corporate walls  -  is one of the most important ideas in the history of computing.

And yet open source, as it is most commonly practised, **fails the majority of human beings on Earth.**

Here is why.

When a project publishes its code on GitHub, it does something remarkable: it makes the *instructions* available to anyone. But instructions written for machines, or for the engineers who programme them, are not actually available to a person who does not already speak that language. A repository full of Python files and a `README.md` that begins with `pip install` is not accessible to someone who has never used a terminal. It is transparent in theory. It is a closed door in practice.

**Open source gave the world the recipe. It forgot to teach people how to cook.**

The result is a two-tier knowledge system disguised as equality. Developers can read the source, fork the project, understand exactly what is happening. Everyone else must simply trust that what they were told about the software is true. They have been given freedom in principle while retaining dependence in practice.

This is not a failure of intention. It is a failure of **communication methodology.**

---

## Part Two: The Gorilla Unleashed Philosophy

The name comes from a simple image.

A gorilla in a cage is not limited by its intelligence or its strength. It is limited by the structure around it. Open the cage, and the animal does not become more capable  -  it already was. What changes is its access to the full expression of what it already is.

Most people walk around as caged gorillas. Not because they lack intelligence. Not because they lack curiosity. Because the structures around knowledge  -  the jargon, the assumed expertise, the culture of "if you don't know this already you probably shouldn't be here"  -  function exactly like bars.

**The Gorilla Open Source Philosophy is not about software. It is about structural access to knowledge.**

It holds three things to be true:

**1. Hardware and capability are only the beginning.**  
Unleashing the full performance of a machine, a model, or a system matters  -  but it is the smallest part of the work. The larger work is making what that capability *does* understandable to every person it affects.

**2. Transparency must be legible, not merely visible.**  
Publishing code satisfies a legal and ethical standard of openness. But openness without comprehension is a formality. True transparency means that any person  -  regardless of their technical background  -  can understand *what* a system does, *why* it was built that way, and *what consequences* it may have for them. If they cannot read it, it is not truly open.

**3. Education is not optional. It is the product.**  
Every project built under this philosophy treats documentation, explanation, and accessible language as first-class deliverables  -  not afterthoughts, not README files written at midnight before a launch. The explanation is part of what is being built.

---

## Part Three: The Dual-Track Documentation Standard

The practical methodology that emerges from the philosophy above is called **Dual-Track Documentation.**

The idea is straightforward: every significant piece of work produces two parallel explanations, written simultaneously, covering the same material.

### Track One: The Human Track

Written in plain language. No assumed knowledge. Explains *what* the system does from the perspective of the person who will use it or be affected by it. Uses analogies, examples, and real-world consequences. Answers the question a non-technical person would actually ask: *"What does this do to me, or for me?"*

This track is not a dumbed-down version of the technical document. It is a complete and honest explanation in a different language. It does not omit complexity  -  it translates it.

### Track Two: The Developer Track

Written with technical precision. Explains *how* the system works: the architecture, the data flows, the design decisions, the trade-offs made and why. Uses correct terminology. Assumes programming literacy but not familiarity with this specific project. Answers the question a technical reviewer would ask: *"How does this actually work, and could I audit, modify, or improve it?"*

### Why Both Must Exist Simultaneously

The two tracks are not alternatives. They are not "pick one based on your audience." They are always produced together, because:

- **Accountability requires both.** A system that only has technical documentation can be audited by developers but not by the people it affects. A system that only has plain-language documentation cannot be independently verified. Only when both exist is the system genuinely transparent.

- **Each track improves the other.** Writing a plain-language explanation forces the developer to confront whether they truly understand what they built. Translating something into everyday language reveals assumptions and gaps that technical documentation can hide. The discipline of writing for non-experts makes the technical documentation more honest.

- **Neither audience should have to trust the other.** A layperson should not have to trust that the developer's summary of the technical document is accurate. A developer should not have to translate the plain-language document into something auditable. Both should be able to read what was written for them directly.

---

## Part Four: What This Looks Like in Practice

A project built under this philosophy will always include:

**For the layperson:**
- A plain-language description of what the tool does
- An honest account of what data it uses, and what it does with that data
- A clear statement of what the tool cannot do, and where its judgement should not be trusted
- Real examples of inputs and outputs, explained in plain English
- A description of any risks or limitations the user should know about

**For the developer:**
- Full source code, version-controlled and readable
- Architecture documentation explaining why decisions were made, not only what they are
- A description of every external dependency and why it was chosen
- An honest account of known failure modes and edge cases
- A clear statement of what the code does not yet do

**For both, in the same document when possible:**
- A changelog written so that both a layperson and a developer can follow how the project evolved
- A statement of intent: what problem this is trying to solve, and for whom

---

## Part Five: On Operating System Modification and This Philosophy

This philosophy was developed in the context of building a Windows 11 optimization framework - specifically in the construction of a system where the stakes for non-technical users are real (system stability, telemetry privacy, network security, and OS bootloader integrity).

When scripts modify the registry, disable core services, or alter network configurations under this philosophy, they are required to hold two audiences in mind simultaneously. The code written must be technically sound, rigorously cited, and safe. The explanations produced must be genuinely accessible. Neither task is subordinate to the other.

This document also serves a secondary purpose: context for anyone contributing to or auditing this repository. When a contributor reads this document, they understand that:

- The person building this is committed to making their work understandable to everyone, not just sysadmins
- Documentation and explanation are part of the deliverable, not optional additions
- Plain language is not simplification - it is a parallel form of rigour
- The aim is not to impress technically sophisticated readers with obscure registry hacks; it is to leave no reader behind

---

## Part Six: On Transparency and Auditing

This document, and the modules built under this philosophy, are intentionally written to be readable by anyone reviewing the work - including security researchers checking the scripts for malware, and average users checking to see if a tweak will brick their machine.

That is not a concession. It is a feature.

If an OS modification cannot be explained clearly to someone who does not already know how the Windows kernel works, that is a warning sign about the modification - not about the reviewer's expertise. The commitment to transparency here is not performative. It is structural.

Reviewers, experts, and laymen are all part of the intended audience. The same dual-track principle applies: the technical details (Microsoft Learn citations, registry keys, service dependencies) are visible and auditable; the intent and consequences (what this actually does to the laptop) are explained in plain language.

There is nothing here that benefits from being hidden behind "bro science" or "trust me bro" forum logic.

## Summary: The Core Commitments

For anyone who has read this far and wants the short version:

1. **Open source must mean open to everyone, not only to engineers.**
2. **Every project produces two forms of documentation: one for humans, one for developers � both complete, both honest.**
3. **Explanation is not an add-on. It is the work.**
4. **The measure of transparency is not whether the code is published. It is whether a non-technical person affected by the system can understand what it does.**
5. **No one should have to trust a summary they cannot verify. Both tracks of documentation exist so that everyone can read what was written for them.**

---

## Document History

| Version | Date | Notes |
|---|---|---|
| 1.0 | 2026-08-28 | Initial manifesto, adapted for the Windows 11 Optimization Framework. |

---

*This document may be shared freely, referenced in project READMEs, included in AI assistant context, or cited in conversation. Its purpose is to make re-explanation unnecessary. Use it accordingly.*


### The machine we build for

Gorilla software is built for people with old hardware and little money: a kid in Africa, a pensioner, anyone with no
credit card and data sold by the megabyte.

Their computer is a budget laptop from about 2010 (we design for laptops: if it runs on a laptop of that era, it runs
on a desktop of that era). A typical one: a 15.6-inch Acer, Toshiba or Dell, Core i3 or Celeron, 2 to 4 GB, 5,400 rpm
disk, Windows 7. It is still the reality on the ground in many places today.

| | Normal | Top of the range (rare) |
|---|---|---|
| Processor | Celeron, Pentium or first-generation Core i3: 2 cores, about 1.5 to 2.5 GHz, no AVX2 | Core i3 |
| RAM | 2 to 4 GB | 8 GB (already a luxury) |
| Disk | spinning hard disk, 5,400 rpm, 250 to 500 GB, nearly full | 7,200 rpm hard disk. No SSD, no NVMe |
| Graphics | built into the processor (Intel GMA or HD) | a small separate card |
| Cooling | one small fan, dust inside, dried thermal paste: the processor slows down when hot, then shuts down | a clean fan |
| Battery | worn out: runs only on the charger | a few hours |
| Screen | 1366 x 768 | the same |
| System | Windows 7 or an old Linux, sometimes 32-bit | Windows 10 |
| Network | a few KB/s, paid by the megabyte, often cut | slow broadband |

**The rule: if it cannot run on that whole machine, it is wrong.** The limits come together, never one at a time:
a Celeron, Pentium or sub-i3 processor (2 slow cores, no AVX2) AND 2 to 4 GB AND a 5,400 rpm disk AND one small dusty
fan. "It has 4 GB but an i7" or "4 GB but an SSD" is not our user. Never assume a faster part to make a design fit.
This holds for every tool, hook, loop, background job and build step, in every Gorilla project: past, present and
future.

What this means for the code:

- **Memory:** all background work together fits in 300 MB. One listener per machine, under 50 MB.
- **Processor:** a hook finishes in under 1 second on 2 slow cores and leaves nothing running. No busy loops.
- **Disk:** a spinning disk is slow at many small reads and writes. Read and write few, large files; never rescan a
  whole folder tree on every event.
- **Heat:** a hot laptop slows down, then shuts down. Never keep every core busy for long. Leave room for the fan.
- **Network:** work offline first; send only what is needed, small.

A 64 GB workstation is the developer's machine, not the user's. Something that "works here" has not been tested.
A computer that overheats or runs out of memory ends every long job. Protecting the machine comes before speed.

Sources for the table: budget laptops of 2010 and 2011 (TechSpot buying guide, first half of 2011; Kotaku best
notebooks of 2010).
