# AI Governance One-Page Summary

<a id="top"></a>

## What is AI Governance?

AI Governance is the set of rules, roles, processes, and technical safeguards that make AI safe, fair, transparent, and accountable.

It covers the full AI life cycle:

- Design
- Training
- Testing
- Deployment
- Monitoring
- Auditing
- Failure handling

---

## The Six-Step Path

```mermaid
flowchart TD
  A["Step 1: Vocabulary and Failures"] --> B["Step 2: Risks"]
  B --> C["Step 3: Ethics by Design"]
  C --> D["Step 4: Organizational Governance"]
  D --> E["Step 5: Global Regulation"]
  E --> F["Step 6: Change Management and Digital Literacy"]
```

---

## Step 1: Vocabulary and Failures

AI Governance tools range from voluntary policies to binding laws.

| Type | Meaning |
|---|---|
| Policy | Non-binding organizational blueprint |
| Regulation | Binding legal rule |
| Soft law | Non-binding standard or principle |
| Voluntary guideline | Recommended practice |

Real-world failures show why governance matters:

- Biased algorithmic grading
- False AI plagiarism accusations
- Unfair credit scoring
- Privacy violations

```mermaid
flowchart LR
  A["AI failure"] --> B["Bias"]
  A --> C["Lack of transparency"]
  A --> D["No human appeal"]
  A --> E["Poor oversight"]
```

---

## Step 2: Identify and Categorize Risks

AI risks come from:

```mermaid
flowchart TD
  R["AI risk"] --> A["Algorithm"]
  R --> D["Data"]
  R --> M["Misuse"]
```

### Main risks

| Risk type | Examples |
|---|---|
| Pre-Generative AI risks | Bias, privacy, lack of transparency, job displacement |
| Generative AI risks | Deepfakes, misinformation, intellectual property disputes |

### Risk-based approach

The EU AI Act uses four risk tiers:

| Risk level | Example | Requirement |
|---|---|---|
| Minimal | Spam filter | Little oversight |
| Limited | Chatbot | Disclosure |
| High | Credit, grading, healthcare | Strong controls |
| Unacceptable | Social scoring | Banned |

```mermaid
flowchart TD
  M["Minimal"] --> L["Limited"]
  L --> H["High"]
  H --> U["Unacceptable"]
```

---

## Step 3: Ethics by Design

Ethics by Design means building ethical safeguards into AI early, during ideation.

```mermaid
flowchart LR
  A["Ideation"] --> B["Identify ethical risks"]
  B --> C["Design safeguards"]
  C --> D["Technical mitigations"]
  D --> E["Testing and review"]
```

### Bias mitigations

| Method | Meaning |
|---|---|
| Data enrichment | Add missing or underrepresented data |
| Oversampling | Increase weight of underrepresented examples |
| Synthetic data | Create safe simulated examples |

### Privacy practices

| Practice | Meaning |
|---|---|
| No hidden consent | Clear, explicit user consent |
| Change call-outs | Notify users when data practices change |
| Withdrawal protocols | Allow users to easily withdraw consent |

---

## Step 4: Organizational Governance

AI Governance is a multi-layered process.

```mermaid
flowchart TD
  A["Developer self-regulation"] --> B["Peer review"]
  B --> C["Ethics Board"]
  C --> D["Business executives"]
  D --> E["Independent audits"]
```

### Key roles

| Role | Focus |
|---|---|
| AI Ethicist | Evaluates ethical risks |
| Chief AI Ethics Officer | Leads AI ethics strategy |
| AI Audit Officer | Reviews compliance and risk |
| Ethical AI Architect | Designs ethical AI systems |

Organizations should maintain:

- Algorithmic inventories
- Risk definitions
- Residual risk thresholds
- Regular impact assessments

---

## Step 5: Global Regulations

```mermaid
flowchart TD
  G["Global AI Governance"] --> EU["EU AI Act"]
  G --> US["US NIST AI RMF"]
  G --> CN["China interim GenAI rules"]
  G --> UK["UK innovation-led approach"]
  G --> CAN["Canada high-risk focus"]
  G --> INT["OECD, UNESCO, ISO standards"]
```

| Region | Approach |
|---|---|
| EU | Binding risk-based law |
| US | Voluntary framework and executive action |
| China | Targeted interim Generative AI rules |
| Canada | High-risk system focus |
| UK | Innovation-led |
| International | Shared principles and standards |

---

## Step 6: Change Management and Digital Literacy

AI Governance is also a human transition.

```mermaid
flowchart TD
  A["Human-centric AI vision"] --> B["Structured change management"]
  B --> C["Expectation management"]
  C --> D["AI literacy"]
  D --> E["Continuous refinement"]
  E --> A
```

Users should:

1. Approach AI output with healthy skepticism.
2. Question context and bias.
3. Verify important information.
4. Use multiple trusted sources.
5. Keep human judgment in control.

```mermaid
flowchart LR
  A["AI output"] --> B["Question it"]
  B --> C["Verify it"]
  C --> D["Use responsibly"]
```

---

## Final Takeaway

AI Governance is not only about technology.

It is about:

- People
- Processes
- Policies
- Technical safeguards
- Legal compliance
- Organizational accountability
- Public trust

> The goal is not to stop AI innovation. The goal is to build AI that benefits society without causing harm.
