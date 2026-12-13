# asl-realtime-multimodel
# Real-Time ASL Alphabet & Digit Recognition: Static vs. Live Domain-Shift Study

## Project Overview
Deaf and hard-of-hearing individuals face daily communication barriers because most people do not understand sign language. This project builds a real-time American Sign Language (ASL) fingerspelling recognition system (`A–Z`, `0–9`) covering the complete data science pipeline: exploratory data analysis, preprocessing, augmentation, model training, and evaluation.

We systematically compare three distinct modeling paradigms—**Convolutional Neural Networks (CNNs)**, **MediaPipe Hand-Landmark Classifiers**, and **YOLO Object Detectors**—and investigate why models that perform well on static benchmark images often degrade on live camera input.

## Repository Structure
```text
asl-realtime-multimodel/
├── data/
│   └── README.md                      # Dataset source, schema, and download instructions
├── notebooks/
│   └── 01_eda_and_quality_audit.ipynb # Google Colab notebook for Task 4 audit & Task 5 EDA
├── src/
│   └── audit_and_eda.py               # Modular Python script for data auditing & plotting
├── reports/
│   ├── figures/                       # 300-DPI visualizations generated during EDA
│   ├── image_level_audit.csv          # Automated image-level audit metrics
│   └── Assignment3_Report.pdf         # Compiled Assignment 3 deliverable
├── .gitignore
├── requirements.txt
└── README.md
```

## Setup & How to Run
1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
2. **Download the dataset:**
   Follow the instructions in `data/README.md` to download the Kaggle dataset into `data/raw/asl_dataset/`.
3. **Run the Data Quality Audit & EDA script:**
   ```bash
   python src/audit_and_eda.py
   ```

## Team Members (Group of 5)
* **Member 1:** Mataiba Rehman  F24608007
* **Member 2:** Farkhunda Latif F24608060
* **Member 3:** Zoya Rasool F24608056
* **Member 4:** Areeba Zeb F24608022
* **Member 5:** Emaan Shakeel F24608001

