# MIND-MT data release

The data used in the experiments of *Towards Interpretable Machine Translation
Evaluation: A Diagnostic Framework Based on Semantic, Fluency, and Morphological
Quality Dimensions* (Aratoğlu & Taşcı).

| File | Rows | Content |
|---|---|---|
| `wmtda_en-tr_2017-2018_merged.csv` | 5,171 | Merged WMT17 + WMT18 English–Turkish Direct Assessment segments used for every experiment in the paper |
| `case_study_en-tr.csv` | 8 | The case-study segments with per-rater human scores |

UTF-8, comma-separated, with a header row.

## `wmtda_en-tr_2017-2018_merged.csv`

| Column | Meaning |
|---|---|
| `segment_id` | Stable row identifier, as used in the code's artifacts |
| `year` | WMT campaign: `2017` (2,039 rows) or `2018` (3,132 rows) |
| `src` | English source segment |
| `mt` | Turkish machine translation output |
| `ref` | Turkish reference translation |
| `da_z` | Segment-level human Direct Assessment score, z-normalised per annotator by WMT (higher is better) |
| `cv_fold` | Fold (0–4) of the source-grouped five-fold cross-validation used for all out-of-fold results |

**Provenance.** The rows are the `lp == "en-tr"` subset of the Hugging Face dataset
[`RicardoRei/wmt-da-human-evaluation`](https://huggingface.co/datasets/RicardoRei/wmt-da-human-evaluation)
(revision `301de385bf05b0c00a8f4be74965e186164dd425`), which compiles the WMT Metrics
Shared Task Direct Assessment judgments. Those judgments were originally collected
in the WMT17 and WMT18 campaigns (Bojar et al., 2017; Bojar et al., 2018). The 2017 and 2018
subsets share no source and no reference segments.

**Folds.** `cv_fold` groups segments by source sentence: every translation of
the same source falls in the same fold, so no source sentence is seen in both training
and evaluation. There are 3,206 distinct sources, and none spans more than one fold.

## `case_study_en-tr.csv`

| Column | Meaning |
|---|---|
| `case_id` | 1–8 |
| `sentence_type` | Syntactic type: Simple, Compound, Complex, Compound-Complex |
| `src`, `mt`, `ref` | English source, Turkish machine translation, Turkish reference |
| `rater_1` … `rater_7` | Score from each of seven translators, on a 0–10 scale (higher is better); raters are anonymised |
| `human_mean` | Mean of the seven ratings |

## License and attribution

**WMT-DA subset** (`wmtda_en-tr_2017-2018_merged.csv`): redistributed under the
Apache-2.0 license of the source dataset; see `LICENSE-WMT-DA.txt`. Please also cite
the WMT findings papers when you use it.

**Case-study data** (`case_study_en-tr.csv`): originates from the paper below. It is
**not** covered by the Apache-2.0 license. Please cite the paper and contact its authors
about reuse.

> Küçükaya, S., Taşcı, T., Doruk, E., & Çelebi, N. (2018). İngilizceden Türkçeye Nöral
> Makine Çevirisinin Başarım Değerlendirmesi. *4. Uluslararası Filoloji Sempozyumu*.
> Asos Yayınevi.
