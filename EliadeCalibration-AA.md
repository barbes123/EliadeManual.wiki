# Use Andrei N. 

    git clone https://github.com/ZeEzTw/RootCalib.git

# Use Andrei P.

    git clone https://github.com/32-Byte/GammaSet.git
    git submodule update --init --recursive



Cd to GammaSet
    
    cd GammaSet/

Compilation

    g++ -g -O0 -o gammaset gammaset.cpp ./src/*.cpp -I./include `root-config --glibs --cflags --libs`

in py_calib_aa.py setup path variable

    path = '/data10/live/IT/GammaSet'


# 156Eu Germanium Detector example:
py_b -s 2 -r 158 -d 101 140 -vol 999 999 -prefix mDelila_raw --peakthresh 0.01 --fitrange 10 --calib --processjson --plots --update-lut
# 60Co Scintillator
py_b -s 7 -r 186 -d 101 140 -vol 99 99 -prefix mDelila_raw --peakthresh 0.2 --calib --plots --update-lut



# GammaSet Spectrum Analysis Workflow

## Table of Contents
1. [Overview](#overview)
2. [Components](#components)
3. [Workflow Steps](#workflow-steps)
4. [Best Practices](#best-practices)

---

## Overview

This document outlines the workflow for energy calibration and spectrum analysis using **py_calib_batch**, **GammaSet**, and **EliadeSorting**. The process converts raw ROOT files to energy-calibrated spectra through peak detection, fitting, and calibration using lookup tables (LUTs).

---

## Components

### Tools

**py_calib_batch**
- Python interface for GammaSet providing batch processing, plotting, and efficiency calculation
- Key command structure:
  ```python
  command_line = (
      f"{path}/gammaset -f selected_run_{runnumber}_{volume}_eliadeS{server}.root "
      f"-rp {lut_recall_file} -sc {start_col} -ec {end_col} -s {source} "
      f"-pd {poly_degree} -fd {final_degree} -br {fit_range} -peakthresh {threshold}"
  )
  ```
- Important flags (can be used independently):
  - `--calib`: Enables GammaSet calibration analysis
  - `--plots` + `--processjson`: Generate calibration quality plots
  - `--enerplots`: Show energy shifts across volumes
  - `--update-lut`: Create new LUT_ELIADE files with calibration data

> **Note**: Each flag can be used independently - if calibration is already done, you can run just `--plots`, `--enerplots`, or other options without repeating the full analysis.

**GammaSet**
- Core analysis engine for peak detection, fitting, and polynomial coefficient calculation

**EliadeSorting**
- Converts raw ROOT files to selected spectra using LUT parameters

### Configuration Files

**LUT_ELIADE**
- Controls spectrum conversion parameters in EliadeSorting
- Symbolic link in `py_calib` directory pointing to `onlineEliade` repository

**LUT_RECALL**
- Defines GammaSet analysis parameters (bounds, fit limits, filtering)
- Symbolic link in `py_calib` directory pointing to `onlineEliade` repository

**Link Management Scripts**
- `run_me.sh`: Sets same LUT_ELIADE file for all volumes and executes EliadeSorting for each file
- `py_me.py`: Sets individual LUT_ELIADE files per volume and executes EliadeSorting for each file

> **Note**: EliadeSorting processes one file/volume at a time. The scripts loop through all files to complete batch processing.

**onlineEliade Repository**
- Git repository storing lookup tables and calibration data

---

## Working Directory Structure

The typical working environment follows this directory structure:

```
s7/                           # Server directory (e.g., s7, s9, etc.)
├── root_files/              # Contains raw ROOT files from experiment
│   ├── run170_0_eliadeS7.root
│   ├── run171_0_eliadeS7.root
│   └── ...
└── selector_yourname/       # Your working directory
    ├── run_me.sh           # Script for uniform LUT processing
    ├── py_me.py            # Script for individual LUT processing
    ├── LUT_ELIADE          # Symbolic link to onlineEliade
    ├── LUT_RECALL          # Symbolic link to onlineEliade
    ├── selected_run_*_calib/  # Generated calibration directories
    └── ...                 # Analysis outputs and processed files
```

### Working Process:
- **Work from**: `selector_yourname/` directory
- **Raw data location**: `../root_files/` (parent directory)
- **Processing scripts**: Execute `run_me.sh` or `py_me.py` from `selector_yourname/`
- **Output location**: Selected files and analysis results appear in `selector_yourname/`

This structure keeps your analysis work separate from the raw data while maintaining easy access to source files.

---

## Setup and Prerequisites

### Initial Setup
All main components should be installed in your home directory:
- `py_calib_batch` 
- `gammaset`
- `EliadeSorting`
- `onlineEliade`

### Setting Up Symbolic Links
Before starting analysis, you need to configure the LUT symbolic links in the `py_calib` directory:

```bash
# Go to py_calib directory
cd ~/py_calib

# Remove existing links (if any)
rm LUT_ELIADE LUT_RECALL

# Create new symbolic links to onlineEliade repository
ln -s ~/onlineEliade/path/to/LUT_ELIADE.json LUT_ELIADE
ln -s ~/onlineEliade/path/to/LUT_RECALL.json LUT_RECALL
```

> **Note**: The LUT files exist in both locations - the working copies are in `py_calib` as symbolic links, while the master files are stored in the `onlineEliade` repository.

### Getting Scripts
- `run_me.sh` and `py_me.py`: Obtain these from other servers/users or existing analysis directories
- `bulk_extract_times.py`: Located in the py_calib repository

---

## Workflow Steps

### Step 1: Convert Raw Files to Selected Spectra
1. Execute `run_me.sh` to set up uniform LUT_ELIADE symbolic links and process all files
   - Script automatically finds raw ROOT files in `../root_files/` directory
   - Script loops through each raw ROOT file
   - Applies same LUT_ELIADE configuration to all volumes
   - Executes EliadeSorting for each file individually
2. **Output**: Selected ROOT files (e.g., `selected_run_187_0_eliadeS7.root`) containing `mDelila_raw` spectra appear in your `selector_yourname/` working directory

> **Note**: `mDelila_raw` spectra are independent of LUT_ELIADE calibration parameters

### Step 2: Analyze Spectra and Calibrate
1. Configure **LUT_RECALL** parameters:
   - Set detection thresholds and energy bounds (see `onlineEliade` repository for template examples)
   - Remove problematic reference peaks (e.g., merged peaks)
   - Inspect `mDelila_raw` spectra to optimize parameters
2. Run `py_calib_batch --calib` to analyze spectra and calculate polynomial coefficients
   - py_calib_batch handles source information and timing data using run tables and setup files in its directory
3. Run `py_calib_batch --plots --processjson` to evaluate calibration quality
4. **Output**: `_calib` directories containing JSON files with polynomial coefficients

> **Note**: If some volumes fail calibration, you can handle them manually, adjust LUT_RECALL parameters, or review your setup configuration.

### Step 3: Update LUT_ELIADE Files
1. Run `py_calib_batch --update-lut` to generate volume-specific LUT files
2. Move generated directory to `onlineEliade/Lookuptables/<server>/`
3. **Output**: Updated LUT files for production use

### Step 4: Generate Calibrated Spectra
1. Execute `py_me.py` to process files with volume-specific calibrations
   - Script sets volume-specific LUT_ELIADE symbolic links for each file
   - Executes EliadeSorting for each file with appropriate LUT configuration
   - Loops through all files to apply individual detector calibrations
2. **Output**: ROOT files containing calibrated `mDelila` spectra for each volume

### Step 5: Extract Measurement Times
1. Run `bulk_extract_times.py` in the directory containing raw ROOT files
2. Copy generated JSON timing file to analysis directory
3. **Output**: JSON file with measurement duration data for each volume

> **Required for Step 6**

### Step 6: Verify Calibration Quality
1. Run `py_calib_batch --enerplots` with timing JSON file present
2. Analyze plots to verify:
   - Energy peak alignment across volumes (spread between energy points should be reasonably large)
   - Calibration consistency over time
   - Absence of systematic anomalies
3. If issues found, return to Steps 2-4 with adjusted parameters

### Step 7: Merge Calibrated Files
1. Run `file_merging.py` from `EliadeSorting/EliadeTools/`
2. **Output**: Single merged ROOT file containing summed spectra

---

## Best Practices


---

## Quick Guide: Analyzing a Spectrum

To analyze a spectrum (outside the full calibration workflow), use `py_calib_batch` with these flags:

1. Run with `--calib` to perform spectrum analysis and peak fitting:
   ```bash
   py_calib_batch --calib -f <selected_spectrum_file.root>
   ```
2. Use `--plots` and `--processjson` to generate and view analysis plots:
   ```bash
   py_calib_batch --plots --processjson -f <selected_spectrum_file.root>
   ```

This will produce peak detection results, fit parameters, and visualizations for the selected spectrum file.

---

## Frequently Asked Questions

**Q: Where can I find examples of LUT_RECALL parameters?**  
A: Check the `onlineEliade` repository for template files that show typical parameter configurations.

**Q: What if some volumes fail calibration in Step 2?**  
A: You have several options:
- Handle failed volumes manually
- Reconsider and adjust the LUT_RECALL parameters
- Review your overall setup and configuration

---

## Best Practices

### Before Analysis
- Verify symbolic link integrity for all LUT files
- Create backup copies of baseline LUT files
- Document any LUT_RECALL parameter modifications

### During Analysis
- Monitor `_calib` directory contents and JSON files for troubleshooting
- Use `--plots` and `--processjson` together for quality assessment
- Use `--enerplots` to check cross-volume consistency

### Quality Control
- Ensure timing data is present before running `--enerplots`
- Validate energy peak alignment within expected tolerances
- Check calibration polynomial coefficients for physical reasonableness