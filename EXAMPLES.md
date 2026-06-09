# Examples

This file shows how the framework turns a health education topic into a visual prompt and image output.

The examples use placeholders only. Replace private brand details outside the open repository.

---

## Core Style Preview

The same health education topic can be rendered through different visual styles.

![Core Style Preview](examples/assets/core-style-preview.png)

This preview shows how the framework separates:

- Style 04｜Structured Infographic
- Style 08｜Knowledge Card
- Style 10｜Opinion Editorial
- Style 11｜Viral Educational Comic

---

## Example 1｜Structured Infographic

### Input

```text
Title:
What is a Specialized Diagnostic Test?

Key Message:
Specialized testing ≠ special examination
Specialized testing = disease-specific diagnostics

Audience:
General health education audience

Canvas:
1080x1440

Style:
Style 04｜Structured Infographic
```

### Why This Style

This topic explains a concept through comparison:

```text
general examination
vs
disease-specific diagnostic testing
```

So it needs structure, modules, comparison blocks, and clear visual hierarchy.

### Output

![Structured Infographic Example](examples/assets/structured-infographic-example.png)

### Prompt Pattern

```text
Create a vertical 1080x1440 health education visual for BrandName.
Use Style 04: Structured Infographic.

Title:
"What is a Specialized Diagnostic Test?"

Subtitle:
"Specialized testing is not a special examination. It is disease-specific diagnostics."

Information structure:
1. Common misunderstanding: specialized testing ≠ special examination
2. Correct idea: specialized testing = disease-specific diagnostic testing
3. Comparison: general examination vs specialized diagnostic testing
4. When it is useful: when routine indicators cannot explain the condition
5. Safety note: educational reference only, not a diagnosis

Visual motifs:
Flowchart, comparison cards, simple icon system, clear hierarchy.

Required placeholder elements:
BrandLogo
BrandSlogan
SearchKeyword

Required disclaimer:
This content is for educational reference and cannot replace medical diagnosis.

Avoid:
Fear-based imagery, cure claims, diagnosis claims, prescription instructions, real patient records, platform logos, fake logos.
```

---

## Example 2｜Knowledge Card

### Input

```text
Title:
What Should You Track Before a Follow-Up Visit?

Key Message:
A good follow-up is easier when symptoms, medication, test results, and questions are organized.

Style:
Style 08｜Knowledge Card
```

### Suggested Structure

```text
Module 1: Symptoms
Module 2: Medication
Module 3: Test results
Module 4: Questions for the clinician
Module 5: Next appointment reminders
```

### Best For

- saveable patient education cards
- practical reminders
- beginner guides
- appointment preparation

---

## Example 3｜Opinion Editorial

### Input

```text
Title:
The Hardest Part of Long-Term Care Is Not Always the Bill

Key Message:
Many patients also carry hidden information costs when support systems are missing.

Style:
Style 10｜Opinion Editorial
```

### Suggested Visual Direction

```text
Use a restrained editorial cover composition.
Make the title dominant.
Use BrandSymbol as an abstract focal point.
Use subtle conceptual elements such as a path, calendar, document, or guiding light.
Avoid sensational medical imagery.
```

### Best For

- article covers
- viewpoints
- industry observations
- special topic visuals

---

## Example 4｜Viral Educational Comic

### Input

```text
Title:
"Normal" Does Not Always Mean "No Need to Ask"

Key Message:
A normal result may still need context depending on symptoms, timing, and medical history.

Style:
Style 11｜Viral Educational Comic
```

### Suggested Structure

```text
Panel-like comparison without excessive comic frames:
Misunderstanding: normal result = nothing to discuss
Correction: normal result still needs clinical context
Action: bring symptoms, timing, and questions to the visit
```

### Best For

- cognitive reversals
- social media education
- simplified health explanations
- patient communication

---

## Notes

Generated examples may vary across AI image systems.

Use `prompts/benchmark-prompts.md` to test consistency across tools.

Reject outputs that contain:

- medical claims
- fake logos
- platform logos
- fear-based imagery
- unreadable text
- private brand assets
