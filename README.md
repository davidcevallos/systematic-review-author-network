# Study-Level Author-Overlap Network

This repository contains a Python/Jupyter workflow for identifying shared authorship among studies included in a systematic review and generating a publication-ready study-level author-overlap network.

## Purpose

The workflow evaluates whether included studies share one or more authors. It represents studies as nodes and shared authorship relationships as edges.

The analysis:

- normalizes author names;
- compares all possible pairs of studies;
- identifies shared authors;
- constructs connected network components;
- identifies studies with no detected author overlap;
- calculates the proportion of studies with and without author overlap;
- generates a publication-ready multipanel figure;
- exports auditable node and edge tables.

## Repository contents

- `author_overlap_network.ipynb`: Jupyter Notebook containing the complete analysis and figure-generation workflow.
- `README.md`: Project description and usage instructions.

## Input data

The notebook requires an Excel workbook containing a worksheet named:

```text
Table S1
