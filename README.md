# MIND-MT: Multimodal Interpretable Nonlinear Decomposition for Machine Translation

MIND-MT is a signal-based machine translation quality estimation framework that combines three linguistically motivated modules to predict human quality scores (MQM/DA) for English→Turkish translation.

## Approach

The system computes a **17-dimensional signal vector** from three independent linguistic modules:

| Module | Signals | Description |
|--------|---------|------------|
| **Adequacy** | 3 | Semantic similarity (E5), content-word alignment, length-ratio balance |
| **Morphology** | 5 | Template validity, morph well-formedness, semantic match, feature coverage, fusion fidelity |
| **Fluency** | 9 | GPT-2 perplexity (×2), vowel harmony, consonant legality, nonword rate, suffix boundaries, repetition, punctuation, capitalization |

A small MLP regressor is trained via **5-fold out-of-fold cross-validation** on the signal vector to predict human scores.

## Modes

- **Reference-free**: Signals computed from source + machine translation only
- **Reference-based**: Signals computed using the human reference translation (when available)

## Dependencies

```bash
pip install transformers torch numpy pandas scipy scikit-learn datasets sacrebleu spacy stanza
python -m spacy download en_core_web_sm
python -c "import stanza; stanza.download('tr')"
```

## Key Models

- **E5** (`intfloat/multilingual-e5-large`): Sentence embeddings for semantic similarity
- **Turkish GPT-2** (`ytu-ce-cosmos/turkish-gpt2`): Language model for fluency scoring
- **Stanza**: Turkish morphological parser

## Usage

Run `mind_mt.ipynb` in a Jupyter environment. The notebook loads WMT-MQM or WMT-DA datasets, computes signal vectors, trains the MLP head, and evaluates Pearson/Spearman correlation with human scores.

## Project Structure

```
.
├── mind_mt.ipynb              # Main pipeline
├── signals/
│   ├── mind_mt_sem.ipynb     # Semantic module
│   ├── mind_mt_flu.ipynb     # Fluency module
│   └── mind_mt_morph_cleaned.ipynb  # Morphology module
├── paper/                    # LaTeX manuscript
└── mind_mt_sem_cache/        # E5 embeddings cache
```
