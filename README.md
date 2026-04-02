# Human-Aligned Modular Evaluation Framework for Machine Translation

This project aims to move beyond reducing machine translation evaluation to a single similarity score and instead model the different cognitive judgment axes that humans use when assessing a translation.

Rather than building a black-box scorer, the project focuses on designing a **human-aligned**, **interpretable**, and **modular** evaluator. The core assumption is that translation quality is not a one-dimensional quantity; it emerges from multiple related but distinct evaluation dimensions.

## Motivation

When humans evaluate a translation, they do not only ask whether it is "similar" to the source or reference. They also consider questions such as:

- Does it preserve the same meaning?
- Are critical details retained?
- Are named entities, numbers, dates, and titles preserved correctly?
- Is the translation logically faithful to the source?
- Does it sound natural in the target language?

This project is built on the idea that these judgments should be modeled explicitly as separate but complementary modules.

## Core Philosophy

The framework is based on the following principles:

- Translation quality should not be treated as a single hidden number.
- Each module should answer a distinct human evaluation question.
- Modules should be interpretable and theoretically defensible.
- Different modules should complement each other rather than repeat the same signal.
- Even if a final score is produced, module-level explanations should remain visible.
- The goal is not only prediction performance, but also conceptual correctness and explanatory value.

## Main Evaluation Axes

The current framework is organized around three main axes:

### 1. Adequacy

**Main question:**  
Does the translation preserve the meaning content of the source?

Adequacy captures sentence- or clause-level meaning preservation and focuses on whether the source message is transferred correctly into the target.

#### Subdimensions
- content coverage
- omission / addition sensitivity
- faithfulness / consistency
- event / argument preservation

#### What it covers
- preservation of core meaning
- retention of important information
- consistency of events, roles, and relations

#### What it does not cover
- target-language fluency
- local naturalness
- isolated entity or number matching alone
- tone or register on its own

---

### 2. Referential Fidelity

**Main question:**  
Are critical referential elements preserved correctly in the translation?

This axis focuses on localized but crucial elements such as named entities, dates, numbers, roles, and domain-specific terminology.

#### Subdimensions
- entity preservation
- number / date consistency
- title / role preservation
- key term preservation

#### What it covers
- person, organization, and place names
- dates, measurements, and numerical values
- titles, roles, and technical terminology
- domain-specific referential anchors

#### Why it is separate from adequacy
A translation may preserve general meaning while corrupting important local references.  
Conversely, it may preserve names and numbers while still distorting the overall meaning.

---

### 3. Fluency / Naturalness

**Main question:**  
Is the translation natural, fluent, and well-formed in the target language?

This is a target-side quality axis and evaluates how well the output reads independently of the source.

#### Subdimensions
- grammaticality
- lexical naturalness
- repetition / pathology detection
- punctuation / orthographic quality
- local coherence

#### What it covers
- grammatical well-formedness
- natural lexical choice
- absence of broken or repetitive structure
- readability and local sentence quality

#### What it does not cover
- semantic faithfulness to the source
- preservation of entities or numbers
- logical consistency with source content

## Optional / Future Modules

The following dimensions are considered valuable but are currently treated as optional or future-stage extensions rather than core first-stage axes.

### Pragmatic Equivalence
- register match
- certainty / hedging preservation
- stance / attitude preservation
- emphasis / salience shift
- communicative framing

### Discourse / Structural Coherence
- clause ordering
- connective logic
- referential continuity
- information flow

## Design Principles

The evaluator is guided by several structural constraints:

1. **No redundant modules**  
   Modules should not measure the same phenomenon under different names.

2. **Clear division of labor**  
   Each module must correspond to a distinct evaluation question.

3. **Main axis vs. subdimension distinction**  
   Not every useful feature should become a top-level metric.

4. **Interpretability first**  
   The framework should support transparent reporting and error analysis.

5. **Conceptual validity over raw correlation**  
   A module is not useful merely because it correlates with human scores; it should also measure a clearly defined construct.

6. **Modular reporting over opaque scoring**  
   Even if a final aggregate score exists, the evaluator should preserve module-level outputs and explanations.

## Research Vision

This project currently follows a two-stage research agenda.

### Stage 1: Interpretable Modular Evaluator
Focus:
- defining evaluation axes
- separating modules conceptually
- reducing redundancy
- building interpretable scoring logic
- enabling module-level analysis and explanations

### Stage 2: Learned Fusion / Neural Aggregation
Focus:
- combining structured module outputs
- learning meta-evaluation signals
- neural or neuro-symbolic aggregation
- studying how modular signals can be fused without collapsing interpretability

The present project is primarily concerned with **Stage 1**.

## Expected Contributions

This framework aims to contribute:

- a human-aligned view of machine translation evaluation
- a modular alternative to single-score black-box metrics
- a theoretically cleaner separation of evaluation dimensions
- improved interpretability and failure analysis
- a basis for future learned aggregation methods built on structured signals

## Key Questions for Any New Module

Any proposed metric, feature, or component should be able to answer the following:

1. Which human evaluation question does it address?
2. Does it duplicate another module’s function?
3. Is it a main axis, a subdimension, or an auxiliary analysis?
4. Which failure mode does it capture?
5. Does it improve interpretability?
6. Does it help model the flexibility of human translation judgment?

## Current Hierarchy

### Main Axes
1. Adequacy
2. Referential Fidelity
3. Fluency / Naturalness

### Adequacy
- content coverage
- omission / addition
- faithfulness / consistency
- event / argument preservation

### Referential Fidelity
- entity preservation
- number / date consistency
- title / role preservation
- key term preservation

### Fluency / Naturalness
- grammaticality
- lexical naturalness
- repetition / pathology
- punctuation / orthography
- local coherence

### Optional / Future
- Pragmatic Equivalence
- Discourse / Structural Coherence

## Final Position

This project rejects reducing translation evaluation to a single similarity score.

Instead, it treats translation quality as a **multi-axis human judgment structure** and aims to build an evaluator that is:

- modular
- interpretable
- theoretically grounded
- human-aligned
- extensible to future learned aggregation approaches

The ultimate goal is not merely to assign a score, but to measure the right things at the right level for the right reasons.