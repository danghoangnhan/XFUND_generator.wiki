# Datasets

This page documents the OCR and information extraction datasets compatible with XFUND Generator.

## Supported Formats

XFUND Generator currently supports generating annotations in these formats:

| Dataset | Supported | Description |
|---------|-----------|-------------|
| XFUND | ✅ Yes | Multilingual form understanding benchmark |
| FUNSD | ✅ Yes | Form understanding in noisy scanned documents |
| WildReceipt | ✅ Yes | Receipt OCR and key information extraction |
| SROIE | ❌ No | Scanned receipt OCR (ICDAR 2019) |
| CORD | ❌ No | Consolidated receipt dataset |
| CORU | ❌ No | Post-OCR parsing and receipt understanding |

## 📄 FUNSD

**Form Understanding in Noisy Scanned Documents**

FUNSD is a dataset for form understanding in noisy scanned documents, containing 199 real, fully annotated, scanned forms.

### 🔗 Download

- **Official Website**: [https://guillaumejaume.github.io/FUNSD/](https://guillaumejaume.github.io/FUNSD/)
- **GitHub**: [https://github.com/crcresearch/FUNSD](https://github.com/crcresearch/FUNSD)

### 📄 Paper

- Jaume et al., "FUNSD: A Dataset for Form Understanding in Noisy Scanned Documents" (ICDAR Workshops 2019)
- arXiv: [https://arxiv.org/abs/1905.13538](https://arxiv.org/abs/1905.13538)

### 📌 Format Features

- Word-level bounding boxes
- Entity linking via `key_id`/`value_id` pairs
- Labels: question, answer, header, other

## 🌍 XFUND

**Multilingual Form Understanding Benchmark**

XFUND extends FUNSD to 7 languages: Chinese, Japanese, Spanish, French, Italian, German, and Portuguese.

### 🔗 Download

- **GitHub Releases**: [https://github.com/doc-analysis/XFUND/releases/tag/v1.0](https://github.com/doc-analysis/XFUND/releases/tag/v1.0)

### 📄 Paper

- Xu et al., "XFUND: A Benchmark Dataset for Multilingual Visually Rich Form Understanding" (Findings of ACL 2022)
- PDF: [https://aclanthology.org/2022.findings-acl.253.pdf](https://aclanthology.org/2022.findings-acl.253.pdf)

### 📌 Format Features

- Word-level bounding boxes
- Entity linking via `linking` array (pairs of `[from_id, to_id]`)
- Labels: question, answer, header, other
- Multilingual support

## 🧾 WildReceipt

**Receipt OCR and Key Information Extraction**

WildReceipt contains 1,768 receipt images with 25 key categories and ~69k annotated text boxes for key information extraction.

### 🔗 Download

- Available via MMOCR or PaddleOCR repositories (search for `wildreceipt.tar`)
- MMOCR documentation: [https://mmocr.readthedocs.io/](https://mmocr.readthedocs.io/)

### 📄 Paper

- Hongbin Sun et al., "Spatial Dual-Modality Graph Reasoning for Key Information Extraction"
- arXiv: [https://arxiv.org/abs/2103.14470](https://arxiv.org/abs/2103.14470)

### 📌 Format Features

- Word-level bounding boxes
- No entity linking (simpler format)
- 25 receipt-specific label categories

## 📦 Related Datasets (Not Supported)

These datasets are commonly used in document understanding research but are not currently supported by XFUND Generator:

### 🧾 SROIE (ICDAR 2019)

Scanned Receipt OCR and Information Extraction competition dataset.

- 🔗 **Download**: [https://huggingface.co/datasets/Voxel51/icdar-sroie-train](https://huggingface.co/datasets/Voxel51/icdar-sroie-train)
- 📄 **Paper**: [https://arxiv.org/abs/2103.10213](https://arxiv.org/abs/2103.10213)

### 🧾 CORD

Consolidated Receipt Dataset with Indonesian receipt images.

- 📄 **Paper**: Park et al., NeurIPS 2019 workshop

### 🧾 CORU

Comprehensive Post-OCR Parsing and Receipt Understanding Dataset.

- 🔗 **Download**: [https://huggingface.co/datasets/abdoelsayed/CORU](https://huggingface.co/datasets/abdoelsayed/CORU)
- 📄 **Paper**: [https://arxiv.org/abs/2406.04493](https://arxiv.org/abs/2406.04493)

## 🧠 Tools with Dataset Support

Several libraries provide built-in download support for these datasets:

| Library | Supported Datasets |
|---------|-------------------|
| **docTR** | FUNSD, SROIE, CORD, WildReceipt |
| **MMOCR** | WildReceipt, SROIE, FUNSD |
| **PaddleOCR** | WildReceipt, SROIE, FUNSD |

## See Also

- [[Annotation-Formats]] - Format specifications and usage examples
- [[API-Reference]] - Python API for working with these formats
