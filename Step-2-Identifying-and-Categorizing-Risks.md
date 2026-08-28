# Step 2: Identify and Categorize AI Risks

<a id="top"></a>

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

```mermaid
flowchart LR
  A["AI risk"] --> B["Pre-Generative AI risks"]
  A --> C["Generative AI risks"]
```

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
```

### 1. The Algorithm

Risk can come from the model itself.

Examples:

- The model is too complex to explain.
- The model produces unexpected results.
- The model treats one group unfairly.

### 2. The Data

Risk can come from the data used to train or run the system.

Examples:

- The data is biased.
- The data includes private information.
- Some groups are underrepresented.

### 3. Bad Actors

Risk can come from people who misuse the system.

Examples:

- Generating fake content
- Stealing data
- Manipulating public opinion
- Tracking individuals

---

## Benefits and Harms Are Often Connected

Many AI systems have both benefits and harms.

Example: **Facial recognition**

| Benefit | Harm |
|---|---|
| Faster airport check-in | Mass surveillance |
| Security and safety | Privacy breaches |
| Reduced manual verification | Higher misidentification for underrepresented groups |

This means governance must balance usefulness with safety.

```mermaid
flowchart LR
  A["Facial recognition"] --> B["Benefit: faster check-in"]
  A --> C["Harm: privacy risk"]
  A --> D["Harm: bias in identification"]
```

---

## The Risk-Based Approach

Regulators and organizations often use a **risk-based approach**.

This means:

> The higher the risk, the stronger the controls.

The **EU AI Act** is a major example. It divides AI systems into four risk categories.

```mermaid
flowchart TD
  M["Minimal Risk"] --> L["Limited Risk"]
  L --> H["High Risk"]
  H --> U["Unacceptable Risk"]
```

### EU AI Act Risk Tiers

| Risk Level | What it means | Example | Typical requirement |
|---|---|---|---|
| Minimal risk | Little or no danger | Spam filters | Little or no extra regulation |
| Limited risk | Needs basic transparency | Chatbots, AI-generated content | Tell users they are interacting with AI |
| High risk | Affects important areas of life | Healthcare, education grading, credit scoring | Strong testing, documentation, risk mitigation, data requirements |
| Unacceptable risk | Serious threat to rights or safety | Government social scoring | Banned |

---

## Why Categorize Risk?

Risk categorization helps organizations:

- Focus resources on the most dangerous systems
- Avoid over-regulating harmless AI
- Build public trust
- Meet legal requirements
- Make faster, safer decisions

```mermaid
flowchart LR
  A["Identify risk source"] --> B["Categorize severity"]
  B --> C["Design safeguards"]
  C --> D["Monitor and update"]
  D --> A
```

---

## Key Takeaway

AI Governance is not about eliminating all risk.

It is about:

1. Identifying where risk comes from
2. Understanding how serious the risk is
3. Building the right safeguards
4. Monitoring the system over time

---

## Next

Go to [[Step-3-Ethics-by-Design]].
