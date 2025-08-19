# AddBack short hand:

Use 1.1 (will be obsolete) or 1.2:

1.1

     ~/onlineEliade/tools/AddBackSimTools/addback_run.sh 27 27 999 999 1 3

1.2 or use py alternative:

     ~/onlineEliade/tools/AddBackSimTools/addback_run.py -r 100 100 -v 999 999 -s 4 -ab 1


it will produced _addback_run_161_0_eliadeS1.root_ and _ts_run_161_0_eliadeS1.root_ and converts TH1 and TH2 to ascii

2.

2.1    Link corerct LUT_RECALL.json in py_calib

2.2    Change directory
    
       cd addback_run_161_0_eliadeS1

2.3 run:

    ab.addback -s 3 -r 27 -folds 1 4

or if from the correct folder it can pick up information automatically:

    ab.addback

3.
  
      ab.merge -60Co 1 161 999 -152Eu 1 162 999 -22Na 1 163 999 -54Mn 1 165 999 -137Cs 1 167 999 -56Co 1 170 999 -sim 7 -folds 1 -fit None

# Fold Spectra

     hconverter("selected_run_161_999_eliadeS1.root","mFoldSpecSum_1",16384,0,"AddBack")


# AddBack Time Spectra:

     plot_S1_ts.py



# AddBack From real data

Open file: 

    r selected_run_158_999_eliadeS2.root

Navigate to AddbAck folder

    _file0->cd("AddBack")

Run script _GetAddBack_, this calculates addback using Fold1
    
    GetAddBack(mFoldSpecSum_1)

Exit root and move file

    mv addbackspectra.root addback_run_158_999_eliadeS2.root

Or use _GetAddBackNew_, this calculates addback using HPGe_single spectrum (instead of Fold1).

       GetAddBackNew("selected_run_170_999_eliadeS1.root")

In the root shell run

    hconverter("addback_run_158_999_eliadeS2.root")

Navigate to the addback_run_158_999_eliadeS2 folder and run:
    
    py_addback.py -s 2 -r 158 -d 1 4

Merge data from different sources

    ./merged_addback_plus.py -60Co 1 161 999 -152Eu 1 162 999 -22Na 2 163 999

# AddBack From simulations

The soft is in

    ~/onlineEliade/tools/AddBackSimTools

Navigate:

    cd /eliadedisks/simul/root_files

Arrange the symbolic links as below:

    run3_200_eliadeS10.root -> ../root_files/10M_unshielded_200keV/sorted_AppsSim_0.root

Time sorting and linking can be done by: make_time_sort.py and make_link.py (adjust to your case and copy to root_files) from ~/onlineEliade/tools/AddBackSimTools

where 3 is a run number (can be any); 200 is the energy in keV; and 10 is the serverID for sim. Then:

    cd /eliadedisks/simul/selector_dmitry

and use 
    
    ./run_me_sim.sh 3 3 100 1500

the increment is set to 100; modify if needed.

Run:

    ~/onlineEliade/tools/AddBackSimTools/addback_run.sh 5 5 1600 1600 0


It will run the following scripts:

    addback_me.C
    GetAddBack.C (if flag is "1" - Fold 1) or GetAddBackNew.C (if flag is "0" - HPGe_single)
    hconverter_ab.C


And will produce this type of files: 

    addback_run_3_100_eliadeS10.root

and converted in ascii in

    addback_run_3_100_eliadeS10

the best I was able to do up to now to calculate add back automatically is this

    cd addback_run_3_1400_eliadeS10

    ~/onlineEliade/tools/AddBackSimTools/addback_monoe.sh 1 4 800

if you stay inside selector_dmitry and run: 

    ~/onlineEliade/tools/AddBackSimTools/addback_monoe.sh[run] [foldFrom] [foldTo] [energyFrom] [energyTo] [numberOfEvents]

example
    
    ~/onlineEliade/tools/AddBackSimTools/addback_monoe.sh 5 1 4 1600 1e7

numberOfEvents is number of simulated events (for efficiency)
   

To further make it faster use (adjust to your needs) run_ab_all.sh


    #!/bin/bash
    for run in {200..207}; do
        ~/onlineEliade/tools/AddBackSimTools/addback_run.sh $run $run 200 900 0
        ~/onlineEliade/tools/AddBackSimTools/addback_monoe.sh $run 1 4 200 900 1e7
    done




it will produce a _*.txt_ file with all results (all folds and energies). 