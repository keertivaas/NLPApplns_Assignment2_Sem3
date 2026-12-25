# NLP Applications - Assignment 2

This repository contains the Group 72 submission for **AIML ZG519 – Natural Language Processing Applications, Assignment 2**. The assignment explores information extraction from news text, including named entity recognition and a light relation-extraction pipeline for a media-monitoring use case.

## Repository contents

| File | Description |
| --- | --- |
| `Assignment2_Programming_Group_72.ipynb` | Completed Group 72 programming submission. It covers the CoNLL04 dataset, exploratory analysis, CRF and deep-learning NER approaches, Transformer fine-tuning, LLM-based NER, relation extraction, and a final comparison. |
| `Information_Extraction_Assignment_Template.ipynb` | Blank Jupyter notebook template defining the required assignment sections and submission structure. |
| `Assignment2_IE_PS1.docx` | Original assignment problem statement and instructions, including the programming and situated-learning requirements. |
| `Assignment2_SituatedLearning_Group_72.pdf` | Five-page situated-learning report submitted for Group 72. |

## Programming assignment

The completed notebook uses the DFKI-SLT/CoNLL04 dataset and evaluates several approaches for identifying people, organisations, locations, and `Other` entities:

- Data preparation and exploratory data analysis
- Classical named entity recognition with a CRF
- BiLSTM/BiLSTM-CRF deep-learning models
- A fine-tuned Transformer model
- LLM-based named entity recognition
- Relation extraction for relationships such as `Work_For`, `Live_In`, `Located_In`, `OrgBased_In`, and `Kill`
- Error analysis and a final deployment recommendation

The notebook is intended for Jupyter or Google Colab. Its principal Python dependencies include `datasets`, `transformers`, `torch`, `numpy`, `pandas`, `matplotlib`, `nltk`, `sklearn`, `sklearn_crfsuite`, and `seqeval`.