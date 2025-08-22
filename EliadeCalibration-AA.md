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



#### `-s, --server` (integer, 0-9)
**Default:** 9  
**Description:** Specifies which DAQ ELIADE server to use (s1 through s9). This determines which server's data and configuration files will be processed.  
**Example:** `-s 5` for server 5

#### `-r, --run` (integer)
**Default:** 63  
**Description:** The run number to process. This corresponds to the measurement run number from the DAQ system.  
**Example:** `-r 145` to process run 145

#### `-vol, --volumes` (two integers)
**Default:** [0, 0]  
**Description:** Volume range to process, specified as start and end volume numbers (inclusive).  
**Example:** `-vol 0 5` processes volumes 0 through 5

#### `-d, --domains` (two integers)
**Default:** [100, 109]  
**Description:** Domain range for detector analysis, specified as start and end domain numbers.  
**Example:** `-d 100 140` analyzes domains 100 through 140



### Processing Flags

#### `--calib`
**Description:** Enable calibration fitting process. This runs the main C++ gammaset analysis for each volume in the specified range.  
**Usage:** Add this flag to perform calibration analysis

#### `--processjson`
**Description:** Enable JSON post-processing including serial number updates and efficiency calculations.  
**Usage:** Typically used together with `--calib` to process the results

#### `--plots`
**Description:** Enable generation of detailed plots showing fitting results, efficiency curves, and calibration data.  
**Usage:** Add this flag to generate diagnostic plots

#### `--enerplots`
**Description:** Enable energy-over-time plots to monitor detector stability.  
**Usage:** Requires duration files to be present

#### `--update-lut`
**Description:** Update LUT (Look-Up Table) files with calibration polynomials from the processed data.  
**Usage:** Use after successful calibration to update detector calibration tables

### Special Flags

#### `--norun`
**Description:** Skip the C++ analysis and only perform plotting on already analyzed data.  
**Usage:** Use when you want to regenerate plots without rerunning the analysis

#### `--tail`
**Description:** Use Gaussian fit with tail correction in peak fitting.  
**Usage:** May improve fitting for peaks with asymmetric shapes


### Basic calibration run:
```bash
python py_calib_batch.py -s 5 -r 145 -d 100 140 -vol 0 2 --calib
```
## Processing Workflow

The typical processing order when multiple flags are used:
1. **--calib**: Runs C++ gammaset analysis
2. **--processjson**: Processes the JSON results
3. **--enerplots**: Generates energy vs time plots
4. **--plots**: Creates detailed analysis plots
5. **--update-lut**: Updates calibration tables

Each flag can be used independently, allowing for flexible workflow management.
