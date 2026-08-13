# From AI Draft to Publishable Technical Content

An AI-assisted technical content case study on VPS infrastructure.

**Author:** Kian Esmaeili  
**Project type:** AI Content / Technical Content Workflow  
**Target role:** AI Content Associate

---

## Project in one minute

This repository documents an end-to-end technical content workflow built around a single topic: Virtual Private Servers (VPS).

The objective was not simply to ask an LLM to write an article. The objective was to turn an initial AI draft into a clearer, technically responsible, reader-focused piece through:

**Brief → Draft → Review → Fact-check → Prompt refinement → Human editing → Final article**

The final deliverable is a beginner-friendly article explaining what a VPS is, how virtualization works at a high level, how VPS compares with shared hosting and dedicated servers, and when each option may make sense.

### Start here

- **Final article** — the publication-style output
- **Content strategy** — audience, search intent, keywords, and editorial direction
- **Prompt v1** — intentionally simple baseline prompt
- **Prompt v2** — structured prompt after reviewing the baseline
- **Reviewer prompt** — editorial and technical review criteria
- **Fact-check notes** — technical claims and reference sources
- **Editorial notes** — representative human editing decisions

---

## What this project demonstrates

### AI-assisted content operations

I used an LLM for drafting, restructuring, alternative phrasing, and review support rather than treating it as the final authority.

### Prompt iteration

The first prompt establishes a baseline. The second prompt introduces audience, scope, technical constraints, tone, and claim-level caution.

### Technical content judgment

The workflow specifically looks for statements that sound plausible but may be too broad, such as:

- “A VPS is a physically separate server.”
- “A VPS always gets 100% of its CPU.”
- “A VPS is completely secure.”
- “A VPS is always faster than shared hosting.”

These statements need context, not confidence.

### Human editorial control

The final article was reviewed for accuracy, clarity, audience fit, structure, and overclaiming. AI output was treated as material to evaluate and edit.

---

## Key editorial decisions

The most important part of this case study was not generating the first draft. It was deciding what should be changed before publication.

During review, I focused on five recurring problems in AI-generated technical content:

1. **Absolute claims**  
   Replaced statements such as “always faster” or “completely secure” with technically qualified wording.

2. **Virtual vs. physical resources**  
   Made sure concepts such as vCPU were not presented as direct equivalents of dedicated physical CPU cores.

3. **Provider-dependent behavior**  
   Avoided turning characteristics of one hosting architecture or provider into universal VPS claims.

4. **Security overclaiming**  
   Distinguished virtualization-based isolation from actual application and system security.

5. **Control vs. responsibility**  
   Presented increased VPS control as a trade-off that can also introduce additional operational responsibilities.

These decisions are documented with representative before/after examples in [`editorial-notes.md`](editorial-notes.md).

### What I actually did

My role in this case study was not limited to prompting an LLM. I:

- defined the target audience and search intent
- created and iterated the prompts
- identified technically sensitive claims
- designed the review criteria
- checked claims against technical references
- evaluated AI-generated wording
- made the final editorial decisions
- structured the final publication-style output

The workflow was designed around a simple principle:

> **AI generates possibilities; editorial judgment decides what is publishable.**

---

## My contribution

I defined the content brief, selected the target audience, designed the prompt progression, identified claims that required verification, reviewed the generated material, and made the final editorial decisions.

The important part of the workflow is not that AI was used. It is that AI output was questioned, constrained, checked, and edited before publication.

---

## Content brief

**Working title:** What Is a VPS and How Does It Work?

**Primary audience:** Developers, startup founders, technical freelancers, and technically curious readers with basic web knowledge.

**Search intent:** Informational with a practical decision-making angle.

### Core questions

- What is a VPS?
- How does virtualization make a VPS possible?
- What resources does a VPS provide?
- How is a VPS different from shared hosting?
- How is it different from a dedicated server?
- When does a VPS make sense?
- What responsibilities come with managing one?

### Editorial requirements

- Explain technical concepts in plain English.
- Preserve important distinctions between virtual and physical resources.
- Avoid provider-specific claims unless sourced.
- Avoid universal performance and security promises.
- Use realistic examples rather than marketing language.
- End with a practical decision framework.

---

## Workflow

### Pass 1 — Baseline

A deliberately broad prompt produced a conventional first draft.

The purpose was diagnostic: establish what a generic LLM response gets right, and where it becomes vague or overconfident.

### Pass 2 — Structured generation

The prompt was refined around:

- audience
- search intent
- scope
- technical concepts
- tone
- structure
- claims requiring careful wording
- prohibited hype
- provider-specific assumptions

### Pass 3 — Review

A separate reviewer pass looked for:

- unsupported claims
- oversimplifications
- ambiguous wording
- repetition
- unnecessary jargon
- marketing-style guarantees
- audience mismatch

### Pass 4 — Fact-check

Important technical claims were checked against reference material from authoritative technical sources.

### Pass 5 — Human edit

The article was edited for readability, precision, flow, and practical usefulness.

---

## What changed between the baseline and final workflow?

The main improvement was not simply adding more words to the prompt.

It was moving from generic generation to constrained editorial production.

Instead of asking:

> Write a good article about VPS.

the workflow asks:

> Who is the reader? What decision are we helping them make? Which claims need qualification? Which concepts must be explained? Which statements should not be made without evidence?

That shift is the main lesson of the case study.

---

## Final quality criteria

| Dimension | Question |
|---|---|
| Accuracy | Is the claim technically defensible? |
| Clarity | Can the intended reader understand it? |
| Precision | Does the wording imply more than the evidence supports? |
| Audience fit | Is the explanation appropriate for a non-specialist? |
| Structure | Does every section have a clear job? |
| Readability | Are paragraphs and sentences easy to scan? |
| Trust | Does the article avoid unsupported guarantees and hype? |
| Usefulness | Does the reader leave with a practical understanding? |

---

## What I would operationalize in a production content team

For a larger content operation, I would turn this experiment into reusable assets:

- A standardized content brief
- A claim-level fact-check checklist
- A terminology and style guide
- A versioned prompt library
- Human review checkpoints
- A lightweight content-quality rubric
- Search-intent and keyword templates
- Performance feedback from published content

The goal would be a workflow that is repeatable, measurable, and easy for another editor to audit.

---

## Transparency

This is an AI-assisted content experiment. AI was used during research support, drafting, restructuring, and review. The final editorial direction, verification decisions, and publication-style editing were human-reviewed.

This repository is a case study of a workflow, not a claim that an LLM can replace technical editors or subject-matter review.

---

## Repository structure

```text
.
├── README.md
├── editorial-notes.md
├── article/
│   └── final-article.md
├── prompts/
│   ├── prompt-v1.md
│   ├── prompt-v2.md
│   └── reviewer-prompt.md
├── research/
│   └── fact-check-notes.md
└── strategy/
    └── content-strategy.md
