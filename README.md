# Mica RAG Dataset

Open-source datasets for industrial manufacturing RAG (Retrieval-Augmented Generation) evaluation and OCR-based tolerance dimension recognition.

## Project Overview

This project open-sources two categories of datasets in the industrial manufacturing domain:

1. **RAG Question-Answering Evaluation Dataset**: Question and ground-truth answer pairs for manufacturing equipment manuals and technical documentation, used for evaluating and benchmarking RAG system performance.
2. **Tolerance Dimension Recognition Dataset**: OCR-labeled tolerance dimension annotations from mechanical engineering drawings, used for training and evaluating OCR-based dimension recognition models.

All data is derived from real industrial manufacturing scenarios and is suitable for tasks such as RAG system evaluation, OCR model fine-tuning, and intelligent manufacturing research.

---

## Dataset Details

### Part 1: Tolerance Dimension Recognition Dataset (`tolerance_recognition/`)

A labeled OCR dataset for recognizing tolerance-annotated dimensions from mechanical engineering drawings. Each sample maps an image to its dimension/tolerance text label.

| File | Description | Samples |
|------|-------------|---------|
| `tolerance_train.txt` | Training set — image path + dimension/tolerance label | 159,908 |
| `tolerance_val.txt` | Validation set | 19,955 |
| `tolerance_test.txt` | Test set | 20,137 |
| `char_dict.txt` | Character dictionary (107 unique characters used in tolerance notation) | — |

#### Data Structure

Each line in `tolerance_train.txt`, `tolerance_val.txt`, and `tolerance_test.txt` follows the format:

```
<image_path>\t<label>
```

**Examples:**

```
train/00000.jpg    ▲▲9.7
train/00001.jpg    16.5±0.05
train/00002.jpg    ▲ø99.21 0 -1.2
train/00003.jpg    ▲2.4 +0.01 -0
train/00005.jpg    (A) = 45°
```

The `char_dict.txt` file defines the character set used in tolerance notation, including digits, Latin letters, Greek letters (δ, ø), special symbols (▲, ±, °, ⌀), and mathematical operators.

#### Usage

- Train OCR models for mechanical drawing dimension recognition
- Fine-tune vision-language models for tolerance specification extraction
- Evaluate industrial OCR system accuracy on tolerance notation

---

### Part 2: RAG Question-Answering Evaluation Dataset (`rag_question_answering/`)

An evaluation dataset for benchmarking RAG (Retrieval-Augmented Generation) system performance on industrial manufacturing knowledge bases.

#### Data Structure

`mica_rag_qa.csv` contains the evaluation questions and their ground-truth answers.

| Column | Description |
|--------|-------------|
| `question` | The input question in Chinese |
| `ground_truth` | The expected correct answer |

| File | Description | Samples |
|------|-------------|---------|
| `mica_rag_qa.csv` | RAG Q&A evaluation set (question + ground-truth answer) | 151 |

**Example:**

| question | ground_truth |
|----------|-------------|
| 机器接地电阻应小于多少 | 小于10Ω |
| 机器说明书 221.pdf中注射吹塑中空成型机采用何种控制方式调节压力与流量 | 比例压力、流量控制 |

#### Usage

- Benchmark RAG system performance on industrial/manufacturing domain knowledge
- Evaluate answer generation models for Chinese technical Q&A

---

## Data Sources

- **RAG Q&A Dataset**: Generated from real manufacturing equipment manuals, technical documentation, and machine specification sheets. Questions and ground-truth answers were annotated by domain experts.
- **Tolerance Recognition Dataset**: Collected from mechanical engineering drawings with tolerance dimension annotations. Labels were extracted and verified from actual production drawings.

---

## Usage Recommendations

### 1. RAG System Evaluation
- Use `rag_question_answering/mica_rag_qa.csv` to benchmark RAG systems on industrial manufacturing domain knowledge.

### 2. Tolerance Recognition
- Train OCR or vision-language models on `tolerance_train.txt` with `char_dict.txt` defining the output vocabulary.
- Evaluate on `tolerance_val.txt` and `tolerance_test.txt`.

### 3. Combined Pipeline
- Tolerance recognition models can serve as upstream components for manufacturing document RAG systems, enabling:
  - Automatic extraction of tolerance specifications from drawings
  - Indexing tolerance data for retrieval-augmented Q&A
  - Intelligent manufacturing quality control assistants

---

## Notes

- All Q&A data is in Chinese (Simplified), reflecting the source manufacturing documentation.
- Tolerance labels use standard mechanical engineering notation (ISO/GPS symbols).
- The image files referenced in tolerance recognition datasets are not included in this repository; paths are relative to the original dataset structure.
