# Sym2CWE: Validation-Guided Hierarchical Contrastive Fine-Tuning for Symptom-to-Weakness Retrieval

Research artifacts accompanying the paper, including datasets, evaluation benchmarks, and fine-tuned retrieval models.

**Authors:** Shamim Ehsan, Aritran Piplai, Marvin Weng, Monika Akbar, M. Shahriar Hossain

[Paper (PDF)](https://github.com/shm0007/Sym2CWE/blob/main/Sym2Cwe.pdf)

## Datasets and benchmarks

The [cleaned benchmark](datasets/README.md) contains 4,096 query-label rows across general cybersecurity, healthcare and energy. Its counts differ from the original paper after overlap removal and CSV repairs.

- [Download the CSV](datasets/sym2cwe.csv)
- [Dataset on Hugging Face](https://huggingface.co/datasets/ehsan0007/Sym2CWE)
- [Fine-tuned E5 model on Hugging Face](https://huggingface.co/ehsan0007/Sym2CWE-E5)

## Acknowledgments
Research reported in this publication was supported by the Advanced Research Projects Agency for Health (ARPA-H)
under Award Number D25AC00185-00. The content is solely the responsibility of the authors and does not necessarily
represent the official views of the Advanced Research Projects Agency for Health.
