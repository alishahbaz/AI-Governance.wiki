```markdown
# Step 2: Identify and Categorize AI Risks

## Goal

Learn how to spot AI risks, where they come from, and how to categorize them.

Not all AI systems are equally dangerous.

Governance should be proportional:

- Low-risk AI can move quickly.
- High-risk AI needs stronger controls.
- Unacceptable-risk AI should be banned.

---

## Two Main Risk Eras

AI risk has evolved. We can split it into two broad categories:

1. **Pre-Generative AI risks**
2. **Generative AI risks**

---

## Pre-Generative AI Risks

These are older, foundational risks that still exist today.

| Risk | Simple explanation | Example |
|---|---|---|
| Systemic bias | AI learns unfair patterns from data | A credit model rejects lower-income applicants more often |
| Privacy violations | AI uses personal data without proper consent | Health data used without clear user permission |
| Lack of transparency | Users cannot understand how AI decides | A “black box” model denies a loan with no clear reason |
| Job displacement | Automation replaces some human tasks | Customer service roles reduced by chatbots |

---

## Generative AI Risks

Generative AI can create new text, images, audio, video, and other content. This creates new kinds of risk.

| Risk | Simple explanation | Example |
|---|---|---|
| Deepfakes | Realistic fake audio, images, or video | A fake celebrity video used for fraud |
| Misinformation | Large-scale fake or misleading content | AI-generated fake news stories |
| Intellectual property disputes | AI output may resemble copyrighted work | AI generates text that closely matches a writer’s style or content |

---

## Where Does AI Risk Come From?

AI risk usually comes from three main sources:

```mermaid
flowchart TD
  R["AI Risk"] --> A["Algorithm issues"]
  R --> D["Data issues"]
  R --> M["Misuse by bad actors"]

  A --> A1["Black-box decisions"]
  A --> A2["Unexpected interactions"]
  D --> D1["Bias in training data"]
  D --> D2["Privacy violations"]
  M --> M1["Fraud"]
  M --> M2["Surveillance"]
  M --> M3["Data theft"]
