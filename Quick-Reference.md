# AI Governance Quick Reference

<a id="top"></a>

## Core Idea

> AI Governance is how we make AI safe, fair, transparent, accountable, and useful.

---

## The Six Steps

| Step | Focus |
|---|---|
| 1 | Vocabulary and failure cases |
| 2 | Risk identification and categorization |
| 3 | Ethics by Design and technical safeguards |
| 4 | Organizational governance and roles |
| 5 | Global regulations and standards |
| 6 | Change management and digital literacy |

```mermaid
flowchart TD
  A["Vocabulary"] --> B["Risk"]
  B --> C["Ethics by Design"]
  C --> D["Organization"]
  D --> E["Regulation"]
  E --> F["Human change"]
```

---

## Governance Tools

| Tool | Purpose |
|---|---|
| Policy | Sets principles |
| Voluntary guideline | Recommends best practice |
| Soft law | Non-binding standard |
| Regulation | Binding legal requirement |
| Ethics Board | Reviews ethical risks |
| Audit | Verifies compliance |
| Algorithmic inventory | Documents AI systems |
| Risk assessment | Measures potential harm |

---

## Main AI Risk Sources

| Source | Example |
|---|---|
| Algorithm | Black-box decisions |
| Data | Bias or privacy violations |
| Misuse | Fraud, deepfakes, surveillance |

```mermaid
flowchart TD
  R["AI risk"] --> A["Algorithm"]
  R --> D["Data"]
  R --> M["Misuse"]
```

---

## EU AI Act Risk Tiers

| Risk | Example | Control level |
|---|---|---|
| Minimal | Spam filter | Light |
| Limited | Chatbot | Transparency |
| High | Credit scoring, grading, healthcare | Strong |
| Unacceptable | Social scoring | Banned |

```mermaid
flowchart TD
  M["Minimal"] --> L["Limited"]
  L --> H["High"]
  H --> U["Unacceptable"]
```

---

## Bias Mitigations

| Mitigation | Meaning |
|---|---|
| Data enrichment | Add underrepresented data |
| Oversampling | Increase importance of underrepresented examples |
| Synthetic data | Generate safe simulated examples |

---

## Privacy Practices

| Practice | Meaning |
|---|---|
| Clear consent | Users explicitly agree to data use |
| Change notifications | Users are told when data practices change |
| Withdrawal access | Users can easily remove or update consent |

---

## Organizational Governance Layers

| Layer | Purpose |
|---|---|
| Developer self-regulation | Responsible coding |
| Peer review | Team-level checking |
| Ethics Board | Ethical and compliance review |
| Executives | Strategic decisions |
| Independent audit | External verification |

```mermaid
flowchart TD
  A["Developer"] --> B["Peer review"]
  B --> C["Ethics Board"]
  C --> D["Executives"]
  D --> E["Audit"]
```

---

## Global Regulatory Snapshot

| Region | Approach |
|---|---|
| EU | Binding risk-based law |
| US | Voluntary frameworks and executive actions |
| China | Targeted interim Generative AI rules |
| Canada | High-risk system focus |
| UK | Innovation-led approach |
| International | OECD, UNESCO, ISO-style standards |

```mermaid
flowchart TD
  G["Global AI Governance"] --> EU["EU"]
  G --> US["US"]
  G --> CN["China"]
  G --> CAN["Canada"]
  G --> UK["UK"]
  G --> INT["International standards"]
```

---

## End-User Habits

1. Do not trust AI output blindly.
2. Question context and bias.
3. Check important facts.
4. Use multiple sources.
5. Keep human judgment in control.

```mermaid
flowchart LR
  A["AI output"] --> B["Question it"]
  B --> C["Verify it"]
  C --> D["Use responsibly"]
```

---

## Final One-Liner

> Good AI Governance combines clear rules, technical safeguards, organizational accountability, global coordination, and human judgment.
