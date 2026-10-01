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

The recording script connects to your Muse headband via Bluetooth and records your brainwaves. It automatically saves the data into the `data` folder.

### What to do during the recording
This pipeline was originally designed to evaluate brainwaves while users browse short-form video platforms like TikTok, but **it can be used for any experiment** where you want to mark specific events in an EEG stream! 

The script relies on your keyboard to synchronize behavioral events with the EEG data. Keep the terminal active and use your keyboard to log events:
- **Press the `B` key** to denote the start of a **Baseline period** (e.g., staring at a blank screen before the main task begins).
- **Press the `A` key** to mark an **Event of Interest**. In the original study, this was used to mark every manual *swipe* (or skip) to the next video. You can use it to mark whatever key action your own experiment requires.

### Recording Steps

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

> **Tweaking the Configuration (Optional):** The pipeline is fully automated, but if you want to tweak parameters like frequency bands, selected EEG channels, or which analysis steps to run, you can do so by manually editing the configuration file located at `data_analysis/config.py` *before* starting the pipeline.

1. In your terminal, navigate to the `data_analysis` folder:
   ```bash
   cd ../data_analysis
   ```
2. Run the processing script:
   ```bash
   python run.py
   ```

That's it! The pipeline will automatically discover all the recordings in your `data` folder and process them.

### Where do results get saved?
Once execution completes, a new timestamped folder will be created automatically under `runs/` in the repository root (e.g., `runs/run_20261025_143000/`). This is where all your final results, processed datasets, statistics, tables, and visualizations will be safely stored!

### Redrawing figures and tables
To redraw every figure and table of an existing run without re-running the analysis, run from the `data_analysis` folder:
```bash
python regen_thesis_figures.py
```
This uses the newest folder in `runs/`. Pass a folder name (e.g. `run_20261025_143000`) to pick another run. The script only reads the run data, so it is safe to repeat.

`posthoc_powerline_peakfreq_check.py` runs the read-only post-hoc checks on powerline-noise and Peak Frequency cited in the thesis limitations.
