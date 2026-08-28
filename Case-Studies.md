# AI Governance Case Studies

<a id="top"></a>

## Case Study 1: Algorithmic Grading Bias

### Situation

An educational algorithm adjusted student scores.

### Failure

The algorithm gave lower adjusted scores to students from less advantaged schools and higher adjusted scores to students from affluent schools.

### Root cause

The system amplified existing social and economic bias instead of measuring student performance fairly.

### Consequence

Public outrage and rejection of the algorithmic scores.

### Governance lesson

High-stakes AI systems need:

- Diverse stakeholder review
- Bias testing
- Audits
- Transparency
- Human oversight

```mermaid
flowchart TD
  A["Algorithm adjusts scores"] --> B["School status influences result"]
  B --> C["Bias is amplified"]
  C --> D["Public harm"]
  D --> E["Need for diverse review and audits"]
```

---

## Case Study 2: False Plagiarism Accusation

### Situation

An AI plagiarism detector flagged a student’s work as AI-generated.

### Failure

The flag was incorrect, but the student was still punished.

### Root cause

The institution relied on AI without a proper human appeal process.

### Consequence

An innocent student received a poor grade.

### Governance lesson

AI decisions need human fallback mechanisms, such as:

- Oral exams
- Verbal questioning
- Manual review
- Appeal processes

```mermaid
flowchart TD
  A["AI flags assignment"] --> B["No appeal process"]
  B --> C["Student harmed"]
  C --> D["Need for human review"]
```

---

## General Lessons

| Failure type | Governance fix |
|---|---|
| Bias in outcomes | Diverse data, stakeholder review, bias testing |
| Lack of transparency | Explainable outputs, documentation, public disclosure |
| No human oversight | Appeals, review boards, escalation paths |
| False detection errors | Human verification, alternative assessment methods |
| High-stakes use without testing | Risk categorization, audits, compliance checks |

---

## Related Pages

- [[Step-1-Vocabulary-and-Failures]]
- [[Step-2-Identifying-and-Categorizing-Risks]]
- [[Quick-Reference]]
