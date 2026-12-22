Programming Applications – Final Assignment 2026 (Stage 2)
Title: Implementation in Scientific Python and Generating Hallucinations on a Known Dataset
Institution: Ariel University
Authors: Denis Kutman & Guy Glitzenstein 
Submission Deadline: December 24, 2026
Overview
This repository contains our Scientific Python implementation for generating, segmenting, and analyzing visual hallucinations on MS COCO 2017 Validation (`val2017`).
Dataset: MS COCO 2017 Validation — 20 verified images, each containing at least 2 distinct object categories (10 untouched original images + 10 source images modified into hallucinated outputs).
Generation Model: `stable-diffusion-v1-5/stable-diffusion-v1-5` (`StableDiffusionImg2ImgPipeline`, HuggingFace `diffusers`)
Segmentation Model: `CIDAS/clipseg-rd64-refined` (CLIP-based zero-shot segmentation for computing object area percentage)
Libraries: NumPy, Pandas, Matplotlib, Seaborn, PyTorch, Diffusers, Transformers, Pillow
Repository Structure
```
.
├── README.md
├── Stage2_Hallucinations_Kutman_Glitzenstein.ipynb   # Main runnable Colab / Jupyter notebook
├── images/
│   ├── originals/         # 10 untouched original images from MS COCO 2017 val2017
│   ├── source_for_edits/  # 10 source images used as Img2Img input
│   ├── hallucinated/      # 10 generated images containing hallucinations
│   └── segmentation/      # 10 side-by-side CLIPSeg mask overlay visualizations
└── outputs/
    ├── originals_manifest.csv
    ├── generation_log.json            # Exact prompts, seeds, strength, guidance scale, model ID
    ├── hallucination_analysis.csv     # Per-image quantitative & qualitative table
    ├── object_area_details.csv        # Per-object area % breakdown
    ├── summary_stats.json             # Mean, std, median, min, max area %
    ├── chart_hallucinated_area_bar.png
    ├── chart_area_role_comparison.png
    ├── gallery_10_hallucinations.png
    ├── gallery_10_originals.png
    └── ANALYSIS_REPORT.md             # Auto-generated report template

```
How to Run
Open `Stage2_Hallucinations_Kutman_Glitzenstein.ipynb` in Google Colab.
Select a GPU runtime: `Runtime → Change runtime type → T4 GPU`.
Run all cells sequentially (`Runtime → Run all`).
Inspect the generated images and refine the qualitative notes in `outputs/ANALYSIS_REPORT.md` to describe the exact hallucinated regions you observe in each output.
Download the generated `stage2_hallucinations_repo.zip`, unzip it, and push the folders and files to this GitHub repository.
Reproducibility & Transparency
All exact generation parameters—including `model_name`, `prompt`, `negative_prompt`, `seed`, `strength`, `guidance_scale`, and `num_inference_steps`—are automatically logged to `outputs/generation_log.json` and `outputs/hallucination_analysis.csv` for full cross-reference verification.
