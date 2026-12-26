# Sym2CWE cleaned retrieval benchmark

Read with `pandas.read_csv("sym2cwe.csv")`. UTF-8, quoted comma-separated columns, one physical line per example. Use generated_prompt for retrieval, cwe_id as the reference label and description for provenance only. Using the description or label as input changes the task.

| domain | split | rows | distinct CVEs | distinct CWEs | labels absent from local corpus (rows) |
|---|---|---:|---:|---:|---:|
| general | validation | 1821 | 1720 | 466 | 31 |
| healthcare | test | 1424 | 1114 | 138 | 9 |
| energy | test | 851 | 848 | 151 | 7 |

The split field describes intended use. Prior sector experiments may affect held-out claims. No CVE crosses domains. The 4096 query-label rows include 3783 distinct prompts, 3682 CVEs and 570 CWEs. Preserve repeated prompts for different labels. Each CVE, CWE and prompt combination is unique. Use domain and source_row together as the row key.

## Changes from the research CSVs

Sector inputs already exclude general CVEs. Rows refer to one-based logical CSV records after the header, before repair.

- General rows 1494+1495, 1496+1497 and 1499+1500 were joined at broken description boundaries. The first row supplied IDs and the second supplied the prompt. These are inferred repairs. The output retains the first row number.
- Healthcare row 607 had no valid CVE and was excluded. Energy was retained in full.
- Whitespace runs were collapsed to single spaces. General cve_description became description and the constant cwe_depth was omitted.
- in_cwe_corpus indicates label membership in the research corpus cwe_data.csv. The 47 uncovered examples remain identifiable. Filtering to covered labels gives 4049 rows and changes the benchmark. This flag says nothing about individual top-k rankings.

This is a derived dataset. Historical scores for the original files cannot be attributed to it without a new evaluation. The linked paper lists 1,824 general, 1,440 healthcare and 870 energy queries. The sector filters removed 15 healthcare and 19 energy rows before the repairs described above.


[Paper and GitHub repository](https://github.com/shm0007/Sym2CWE) · [Dataset](https://huggingface.co/datasets/ehsan0007/Sym2CWE) · [E5 model](https://huggingface.co/ehsan0007/Sym2CWE-E5)

**Sym2CWE: Validation-Guided Hierarchical Contrastive Fine-Tuning for Symptom-to-Weakness Retrieval**  
Shamim Ehsan, Aritran Piplai, Marvin Weng, Monika Akbar, M. Shahriar Hossain

CSV SHA-256 `9937ba7198e623e22d062b1362bf9c72c82f012c89af4dcd4bed90617f334228`
