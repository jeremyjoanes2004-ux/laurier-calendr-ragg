# Laurier Academic Calendar RAG

**Author:** Jeremy Joanes  
**Student ID:** 169037356

## Overview

This repository contains a reproducible Retrieval-Augmented Generation (RAG) system built over the Wilfrid Laurier University 2026/2027 Undergraduate Academic Calendar. It compares:

1. BM25 sparse retrieval
2. Dense retrieval using `sentence-transformers/all-MiniLM-L6-v2`
3. Answer generation using `Qwen/Qwen2.5-0.5B-Instruct`

Both retrieval systems use the same generator, prompt, top-k setting, and deterministic generation configuration.

## Repository contents

- `run_all.py` - corpus collection, preprocessing, chunking, retrieval, generation, and evaluation
- `evaluation_questions.json` - 12-question gold evaluation set
- `requirements.txt` - pinned working dependencies
- `results/diagnostic.csv` - no-context diagnostic output
- `results/per_question_results.csv` - per-question retrieval and generation output
- `results/summary.json` - aggregate evaluation metrics
- `results/generated_results_section.md` - generated summary table

## Corpus construction

The program crawls the public Laurier academic calendar, cleans the HTML, preserves titles and source URLs, assigns stable document IDs, and divides long documents into overlapping chunks. The completed experiment collected 350 documents and produced 1,150 chunks.

## Setup

The tested environment used Python 3.11.

```bash
git clone git clone https://github.com/jeremyjoanes2004-ux/laurier-calendr-ragg.git
cd laurier-calendr-ragg
cd laurier-calendr-rag

python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Reproduce all experiments

```bash
python run_all.py
```

This single command:

1. Crawls and preprocesses the corpus
2. Creates overlapping text chunks
3. Runs the no-context diagnostic
4. Builds BM25 and dense retrieval indexes
5. Generates answers with the same local LLM
6. Evaluates retrieval and generation
7. Writes all result files and tables to `results/`

## Configuration

- Random seed: `43`
- Documents collected: `350`
- Chunks produced: `1,150`
- Chunk size: `220` words
- Chunk overlap: `40` words
- Retrieval depth: `top-5`
- Dense encoder: `sentence-transformers/all-MiniLM-L6-v2`
- Generator: `Qwen/Qwen2.5-0.5B-Instruct`
- Decoding: deterministic

## Evaluation set

The gold set contains 12 questions:

- 8 factoid
- 2 multi-hop
- 2 unanswerable

Each entry contains a reference answer, question type, source matching information, and scoring criteria.

## Experimental results

| System | Recall@5 | MRR@5 | Answer accuracy | Citation support | Unanswerable accuracy |
|---|---:|---:|---:|---:|---:|
| BM25 | 0.700 | 0.633 | 0.500 | 0.000 | 0.000 |
| Dense | 0.800 | 0.573 | 0.333 | 0.000 | 0.000 |

Dense retrieval achieved higher Recall@5, while BM25 achieved higher MRR@5 and answer accuracy. The generator did not reliably follow the inline-citation or abstention requirements, which is discussed as a major limitation in the report.

## Reproducibility

The repository includes the complete implementation, corpus-construction script, pinned dependencies, fixed seeds, evaluation set, generated outputs, and a single reproduction command.
