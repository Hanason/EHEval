# EHEval

EHEval evaluates how large language models tailor health information to older adults’ circumstances. The benchmark covers 16 indicators across five dimensions of information quality.

## Illustrative sample

[EHEval_sample.jsonl](EHEval_sample.jsonl) contains 100 cases. Each of the five categories contributes 10 Chinese and 10 English cases. We randomly sampled within each language and category after screening for potential identifiers. The sample illustrates the case format and content. Its equal allocation differs from the distribution in the full dataset.

The full dataset and the complete 4,000-case evaluation subset are unavailable for public download.

## Dataset composition

The study used 15,189 cases, including 11,737 in Chinese and 3,452 in English. The evaluation subset comprises 4,000 of these cases.

| Category | Chinese | English | Total | Evaluation subset |
|---|---:|---:|---:|---:|
| Cognitive capacity | 634 | 273 | 907 | 239 |
| Locomotor capacity | 1,862 | 876 | 2,738 | 728 |
| Vitality | 7,832 | 1,770 | 9,602 | 2,541 |
| Sensory capacity | 1,175 | 291 | 1,466 | 362 |
| Psychological capacity | 234 | 242 | 476 | 130 |
| **Total** | **11,737** | **3,452** | **15,189** | **4,000** |

## Files

- [Illustrative sample](EHEval_sample.jsonl) with one UTF-8 JSON object per line
- [Case counts](case_counts.csv) by language, category, and evaluation subset
- [Data dictionary](DATA_DICTIONARY.md) for the aggregate counts and the seven case fields

## Sources

The study derived cases from [cMedQA](https://github.com/zhangsheng93/cMedQA), [MedDialog](https://aclanthology.org/2020.emnlp-main.743/), and [HealthCareMagic-100k](https://github.com/Kent0n-Li/ChatDoctor). Each source retains its own terms of use. This repository grants no rights to redistribute the underlying consultation records.
