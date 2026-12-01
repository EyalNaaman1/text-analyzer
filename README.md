# Text Analyzer: Character and Relationship Analysis with Graph Algorithms

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Tests](https://img.shields.io/badge/tests-pytest%20%7C%2069%20passing-success)
![Type hints](https://img.shields.io/badge/typed-type%20hints-blue)

A command-line tool that analyzes large texts, such as a whole novel, to find **who the characters are, what is said about them, and how they are connected**. It combines text processing, hash-based indexing and **graph algorithms (BFS, connected components)** to answer questions about the people in a text.

▶ **[Video walkthrough of the design decisions](https://www.youtube.com/watch?v=YIR19_KeYHw)**

---

## What it does

The system is a pipeline of 9 analysis stages. Each stage can run on its own or reuse earlier results that were saved as JSON.

| # | Stage | Technique |
|---|---|---|
| 1 | **Preprocessing**: clean sentences and names, remove stop-words, normalize text | String processing, sets |
| 2 | **K-sequence counting**: count every word sequence of length 1…K | Hash maps (`defaultdict`) |
| 3 | **Character mentions**: count how often each person appears, by full name or nickname | Name mapping |
| 4 | **Search engine**: find all sentences that contain a given word sequence | Indexing |
| 5 | **Character context**: collect the phrases that appear around each person | Per-entity aggregation |
| 6 | **Relationship graph**: link two characters who appear together within a sliding window of sentences, above a threshold | Sliding window, weighted edges |
| 7 | **Connectivity**: are two characters connected within *d* steps? | **BFS** with depth limit |
| 8 | **Fixed-length paths**: is there a simple path of exactly *k* steps between two characters? | **BFS** with path tracking |
| 9 | **Sentence grouping**: group sentences that share at least *t* words | Inverted index and **connected components** |

## Engineering highlights

- **Modular design:** each stage is its own class (`task1.py` … `task9.py`), with shared loaders and graph helpers in `utils.py` and one CLI entry point (`main.py`).
- **Reusable pipeline:** later stages can take preprocessed JSON (`-p`) instead of recomputing, for example building the graph once and querying it many times.
- **Efficient sentence grouping:** an inverted index (word → sentences) means only sentences that share a word are compared, instead of every pair.
- **Robust input handling:** missing files, empty or malformed CSV/JSON, and invalid parameters each give a clear error message.
- **Tested:** 69 unit tests with `pytest` (fixtures, temp files, mocks) plus end-to-end tests that compare CLI output with expected JSON using `deepdiff`.
- **Type-annotated** throughout, with docstrings.

## Usage

```bash
python main.py -t <task> [options]
```

| Option | Meaning |
|---|---|
| `-t, --task` | Stage number (1–9) |
| `-s, --sentences` | Sentences CSV |
| `-n, --names` | People CSV (names and nicknames) |
| `-r, --removewords` | Stop-words CSV |
| `-p, --preprocessed` | Preprocessed JSON input |
| `--maxk` | Maximum k-sequence length |
| `--windowsize`, `--threshold` | Relationship graph parameters |
| `--pairs` | JSON list of character pairs to query |
| `--maximal_distance` | Max BFS depth (stage 7) |
| `--fixed_length` | Exact path length (stage 8) |
| `--qsek_query_path` | JSON of sequences to search (stage 4) |

**Examples**

```bash
# Count all 1- to 3-word sequences
python main.py -t 2 --maxk 3 -s sentences.csv -r REMOVEWORDS.csv

# Build the character relationship graph
python main.py -t 6 -s sentences.csv -n people.csv -r REMOVEWORDS.csv --windowsize 5 --threshold 2

# Are these characters connected within 3 steps?
python main.py -t 7 -s sentences.csv -n people.csv -r REMOVEWORDS.csv \
               --windowsize 5 --threshold 2 --pairs pairs.json --maximal_distance 3
```

Output is printed as structured JSON.

## Running the tests

```bash
pip install pytest deepdiff
pytest test_program.py
```

## Project structure

```
main.py           CLI entry point and argument parsing
utils.py          Shared loaders, name mapping, adjacency-list builder
task1.py–task9.py One class per analysis stage
test_program.py   Unit tests (pytest)
test_cmd.py       End-to-end CLI tests against expected JSON
```

---

**Author:** Eyal Naaman
