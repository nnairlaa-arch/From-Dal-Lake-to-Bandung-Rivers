# From-Dal-Lake-to-Bandung-Rivers
# Cross-regional transfer of SegFormer-B0 for floating plastic segmentation

Code, splits, masks and results for the paper "From Dal Lake to Bandung Rivers...".

## Contents
- `notebook/From_Dal_Lake_to_Bandung_Rivers.ipynb`: full pipeline (Colab, Tesla T4)
- `splits/split_indo.json`: session-based split of the 70 Indonesian images
- `masks_indonesia/`: pixel-level masks drawn by us (CC BY 4.0)
- `results/`: tables reported in the paper

## Data
- FloPWD 2025 (V2) [Mendeley Data, doi: 10.17632/znxjncgjkc.2]
- AquaPlasticWaste 2026 [Mendeley Data copy, doi: 10.17632/zshjxgfmc3.1]
- Indonesian images: subset of FloatWaste (CC BY 4.0), https://huggingface.co/datasets/OliviaWuYJ/sc-floatwaste

## Environment
PyTorch 2.14.1, Transformers 5.24.0, SegFormer-B0 (`nvidia/mit-b0`)

## Run
Set `INDO_DIR` and `OUT_DIR` in cell 1, then run all cells.
