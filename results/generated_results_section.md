# Generated Experimental Results

The crawler collected **350 documents**, which produced **1150 retrievable chunks**.
All systems used top-k = 5, 220-word chunks with 40-word overlap,
the `sentence-transformers/all-MiniLM-L6-v2` dense encoder, and the `Qwen/Qwen2.5-0.5B-Instruct` generator.

| System | Recall@5 | MRR@5 | Answer accuracy | Citation support | Unanswerable accuracy |
|---|---:|---:|---:|---:|---:|
| BM25 | 0.700 | 0.633 | 0.500 | 0.000 | 0.000 |
| Dense | 0.800 | 0.573 | 0.333 | 0.000 | 0.000 |

These automatic results must be manually verified using `per_question_results.csv` before the
final report is submitted. In particular, inspect answer correctness, whether each cited chunk
actually supports the claim, and whether unanswerable questions are handled appropriately.
