# EEG TikTok Pipeline

Welcome to the EEG TikTok Pipeline! This repository contains the tools needed to record EEG data (using a Muse headband) and automatically process that data using a powerful analysis pipeline. 

It is designed to be extremely simple and easy to use, even if you are using the terminal for the very first time!

---

## Getting Started: Installation

First, you need to install the required Python packages so the scripts can run successfully.
Open your terminal, navigate to this folder, and run:

```bash
pip install -r requirements.txt
```

---

## 1. How to Record

The recording script connects to your Muse headband via Bluetooth and records your brainwaves while you browse TikTok. It automatically saves the data into the `data` folder.

1. Turn on your Muse headband and ensure your computer's Bluetooth is enabled.
2. In your terminal, navigate to the `data_collection` folder:
   ```bash
   cd data_collection
   ```
3. Run the recording script:
   ```bash
   python recording_script.py --duration 1800
   ```
   *(This example records for 1800 seconds, which is 30 minutes. You can change this number to whatever you like!)*

Once the recording finishes, a new folder (e.g. `eeg_2026...`) containing your EEG CSV file will be automatically created inside the `data` directory.

---

## 2. How to Process

Once you have recorded your data (and it is sitting safely in the `data` folder), you can run the processing pipeline. 

> **Important Prerequisite:** Before running the pipeline, make sure you open the `data/pre_and_post_survey.csv` file and fill it out for your new recordings. The pipeline requires demographic information (like age and gender) to run correctly. The `ID` column in the CSV must match the dynamic IDs assigned to your recordings (e.g. `P1`, `P2`, `P3`, etc. assigned in alphabetical order of your recording folders).

1. In your terminal, navigate to the `data_analysis` folder:
   ```bash
   cd ../data_analysis
   ```
2. Run the processing script:
   ```bash
   python run.py
   ```

That's it! The pipeline will automatically discover all the recordings in your `data` folder, process them, and output the final results, tables, and visualizations.
