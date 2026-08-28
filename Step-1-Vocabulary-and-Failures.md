# Step 1: Understand the Vocabulary and What Happens When AI Goes Wrong

<a id="top"></a>

## Goal

Learn the basic language of AI Governance and understand why guardrails are needed.

---

## What is AI Governance?

AI Governance is an **overarching framework** for making responsible decisions about AI throughout its entire life cycle.

That means governance covers:

- How AI is designed
- How AI is trained
- How AI is tested
- How AI is deployed
- How AI is monitored
- How AI is audited
- How AI failures are handled

In simple terms:

> AI Governance is the “management system” for AI.

---

## The Governance Spectrum

AI Governance tools exist on a spectrum from voluntary to legally binding.

```mermaid
flowchart LR
  A["Policies and voluntary guidelines"] --> B["Organizational rules"]
  B --> C["Soft law and standards"]
  C --> D["Binding regulations"]
  D --> E["Penalties if violated"]
```

| Type | What it is | Has legal force? | Example |
|---|---|---:|---|
| Policy | An organizational blueprint or principle | No | “Our company will build trustworthy AI.” |
| Voluntary guideline | A recommended practice | No | Industry AI safety guidance |
| Soft law | Non-binding standards or principles | Usually no | International AI principles |
| Regulation or law | Binding legal requirement | Yes | EU AI Act requirements |

### Key Difference

- **Policies** say what should be valued.
- **Regulations** say what must be done.

For example, a policy may say:

> “We will avoid bias.”

A regulation may say:

> “You must test high-risk AI systems for bias before deployment.”

---

## What Happens When AI Goes Wrong?

Small AI failures may only cause minor problems, such as:

- Bad movie recommendations
- Poor search results
- Unhelpful customer support

But serious AI failures can cause real harm, such as:

- Unfair grading
- Wrong credit decisions
- False accusations
- Privacy breaches
- Public manipulation

```mermaid
flowchart TD
  A["AI failure"] --> B["Minor harm"]
  A --> C["Serious harm"]
  B --> B1["Bad recommendation"]
  B --> B2["Poor search results"]
  C --> C1["Unfair grading"]
  C --> C2["False accusation"]
  C --> C3["Privacy breach"]
```

---

## Case Study 1: Algorithmic Grading Bias

### What happened?

An educational algorithm was used to adjust students’ academic scores.

The algorithm adjusted scores based on the historical performance or status of schools.

As a result:

- Students from less advantaged schools received lower adjusted scores.
- Students from affluent schools received higher adjusted scores.

### Why was this a problem?

The algorithm did not create fairness. It amplified existing social and economic bias.

### What was the outcome?

The system caused public anger. Authorities eventually rejected the algorithmic scores and used teacher-estimated scores instead.

### Governance lesson

This was not just a math error. It was a failure of process.

Better governance would have included:

- Diverse stakeholders during design
- Teachers, students, policymakers, and auditors
- Rigorous testing
- Timely audits
- Clear explanation of how decisions were made
- Public disclosure before high-stakes use

```mermaid
flowchart TD
  A["Algorithm adjusts scores"] --> B["School status influences result"]
  B --> C["Bias is amplified"]
  C --> D["Students are harmed"]
  D --> E["Need for diverse review and audits"]
```

---

## Case Study 2: False Plagiarism Accusation

### What happened?

An AI detection tool flagged a student’s assignment as fully AI-generated.

The flag was wrong, but the student still received poor grades.

### Why was this a problem?

Innocent people should not be harmed by a machine error.

### Governance lesson

Even if an institution trusts AI, there must be a human appeal process.

A simple workaround could have helped:

- Conduct an oral exam
- Ask the student verbal questions
- Assess knowledge directly
- Allow the student to explain their work

> **Important rule:** AI should support human judgment, not replace it.

```mermaid
flowchart TD
  A["AI flags assignment"] --> B["No appeal process"]
  B --> C["Student harmed"]
  C --> D["Need for human review"]
```

---

## Key Takeaway

When AI fails, people often say:

> “Algorithms are complex black boxes and cannot be 100% accurate.”

That may be true, but governance says the problem is also about:

- Lack of human review
- Lack of diverse oversight
- Lack of testing
- Lack of appeals
- Lack of transparency
- Lack of fallback processes

```mermaid
flowchart TD
  A["AI failure"] --> B["Was the algorithm biased?"]
  A --> C["Was the data unfair?"]
  A --> D["Was there human oversight?"]
  A --> E["Was there an appeal process?"]
  A --> F["Was the outcome transparent?"]
  B --> G["Better AI Governance"]
  C --> G
  D --> G
  E --> G
  F --> G
```

---

## Mini Quiz

1. What is the difference between an AI policy and an AI regulation?
2. Why did the algorithmic grading system fail?
3. Why should institutions have a human appeal process for AI decisions?

---

## Next

Go to [[Step-2-Identifying-and-Categorizing-Risks]].
