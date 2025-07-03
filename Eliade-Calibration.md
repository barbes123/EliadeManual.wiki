ELIADE DAQ&CALIBRATION 

by Dmitry Testov, Teodora Sebe, and Paul Parlea (2024)


# DATA ACQUISITION

## Global Mode
  
1. Enable the DAQ on the server (s1-...s9)
- Connect to the server: 
ssh eliade@172.18.4.13X (where X = 1,2,3,4,5,6,7,8 or 9; it is the number of the server that you are using) or e1/e2/e3/e4

_TIP_:If you don't know what is the corresponding server for the detector that you are using, access this link:
    http://git-hub-eli.eli-np.ro/~webac/installed/mediawiki/mediawiki-1.24.2/index.php/ELIADE_LUT

and search for that detector. The corresponding server will be on the right side of the table.

- check you should be in ~/DELILA directory

-For Local DAQ edit StartMode in PHA.conf for s1-s8:

_StartMode SYNC_1ST_SW_

- For Global DAQ edit PHA.conf for s2-s8:
  
_StartMode SYNCIN_SLAVE_

for s1:

_StartMode SYNC_1ST_SW_

_TIP1:_ in order to access PHA.conf, use the _vim_ command in Terminal
_TIP2:_  you can exit PHA.conf by pressing _:q_

- run the program _run.py_

_run.py -l local.xml_

2. Open the daq GUI: Access 172.18.4.13X/controller (where X is 1,2,3,4,5,6,7,8 or 9) on Firefox and press the "Configure" button. Fill in the type of source that you are using and press Start.

4. Press STOP and check if the data are on the disks (example /eliadedisks/s5/root_file)
i.e: Wait 10-15 mins so that enough data is taken then press Stop. Close the server (it appears as eliadeS5). Go to the machine that you want to use for the data analyse.
Mention: if you see that you are operating on S5, close the terminal and open a new one (you don't want your line to look like this eliade@eiadeS5, so when you open a new terminal, it will directly send you to the machine that you are using i.e eliade@eliade1 or eliade@eliade2).

In order to check if the data is saved, enter the path from above on Terminal (s5 corresponds to the server that we used earlier, so replace 5 with the corresponding number of the server). When you stopped the measurement, on the right side of the STOP button says "next measurement is 146..." (or something similar, I didn't check to take it word by word) which means that your measurement is 145 and you should look for the ROOT file with number 145.

## Local Mode



- Stop DAQ in a browser got to the controller  http://172.18.4.13X/controller/ and press STOP (X is the server ID from 1 to 8)
- Fill in the elog 



# DATA SORTING


[[DATA SORTING|Eliade Data Sorting]]

# CALIBRATION

## 1. Update the database (json) with new run entries. 
For this, you have to access the json database from py_calib:

    cd ~/py_calib/json/GetRunTable

Mention: You can open the folder one by one if you want to see what's in them

Start the program get_web_json.py to start updating the list

   ./get_web_json.py

You will see something like that

    Requesting ES 1
    validated http://172.18.4.156:8081/ELIADE/GetAllRunList/ES1
    /data10/live/IT/py_calib/json/GetRunTable/data/tmp_ES_1_log.json


Check if the update was done by accessing the data folder 

    cd ~/py_calib/json/GetRunTable/data


Open tmp_ES_X_log.json file with any editor (where X is 1,2,3,4,5,6,7,8 or 9) and check if the file is updated. You should see the latest run at the top of the file, otherwise correct it if needed:

    {
        "runNumber": 139,
        "start": "2024-10-23 11:12:52",
        "stop": "2024-10-24 11:42:00",
        "expName": "ES7",
        "comment": "",
        "source": "60Co",
        "distance": "99"
    },

Should this be the case, copy the missing run(s) from tmp_ES_X_log.json to ~/py_calib/json/run_table_SX.json using any editor.

**IMPORTANT: RESPECT THE SYNTAX OF JSON FILES ! **

## 2. Converting TH2F to ASCII:

Navigate to the selector files

    /eliadedisks/sX/selector_name

In the root environment run:

    hconverter("selected_run_YYY_ZZZ_eliadeSX.root")


X is the server number, YYY is the run number and ZZZ is the version number (Z = 0, 1, 2 ... for individual dataset files; Z = 999 for all individual datasets merged into one file). This will create a folder with the same name as the root file you just executed.

Go to the selected_run_YYY_ZZZ_eliadeSX folder

    cd selected_run_YYY_ZZZ_eliadeSX

## 3. Linking LUTs:

Copy python script to this folder:

    cp -p ~/py_calib/tools/prep_py_calib.py .


Edit it and insert the correct LUTs:

    ELIADE_LUT_source = 'LUT_ELIADE_S4_CL35_60Co.json'
    LUT_RECALL_source = 'LUT_RECALL_S4_RUN52.json'

and change the server ID:

    server = X

Run the script:

    ./prep_py_calib.py 

Check in the symbolic links: 
     
      ~/py_calib/

If the links are not okay or script fails, update the links manually:

    cd ~/py_calib/json/

    ln -s ~/onlineEliade/LookUpTables/s5/LUT_ELIADE_S1_CL34_60Co.json LUT_ELIADE.json

    ln -s ~/onlineEliade/LookUpTables/s5/LUT_RECALL_S4_RUN52.json LUT_ELIADE.json

Comment: If one needs to unlink for whatever reason, the following command will be used:

    unlink LUT_RECALL.json

Check in _~/py_calib/_ that the symbolic links are correct

## 4. Running calibration:

     cd /eliadedisks/sX/selector_name/selected_run_YYY_ZZZ_eliadeS7

Run the program
    
     py_calib.py -s X -r YYY -d 100 140

100 and 140 are, respectively, the startpoint and endpoint of the channel interval for which we do the calibration. They may be adjusted as necessary depending on the circumstances.

If needed, run the following command for some quick on-board help:

     py_calib.py --h


You will get the results in _calib_res_YYY.json_ file and also many plots in the _figures_ folder. Please, check that all the domains are present, check the linearity of calibrations, the efficiencies, peak-to-total and resolutions for each domain. If you are happy, you may proceed to the next step.

To upload new calibration to the LUT table;

    lut.add.calib /home/eliade/onlineEliade/LookUpTables/sX/LUT_CL33_S7_20241022_BGRW.json calib_res_YYY.json

It will create a file which contains new calibration. 

   /home/eliade/onlineEliade/LookUpTables/sX/newcalib_LUT_CL33_S7_20241022_BGRW.json


In the 
    selected_run_YYY_ZZZ_eliadeSX

you will see symbolic links to old and new LUTs. You may use meld (or similar) to check the differences.

Rename the new LUT and update the _run_me.sh_. 

Run again the analysis to apply (and check) the calibration. The TH2F should be well calibrated:

    mEliade->Draw("col") 


## 5. Check calibration in time:

In root_files run (use -h for options): 

    bulk_extract_times.py -r 186 -vol 0 99

Copy file 

    duration_186_eliadeS7.json

to selector_files directory

Setup LUT_RECALL.conf to point to the correct file from py_calib/json/lut_recall

     LUT_RECALL.json -> json/lut_recall/60Co.json


Run:

     py_b -r 186 -s 7 -prefix mDelila -d 110 114 -vol 0 99 --fitrange 300

(--fitrange 300 for CeBr)