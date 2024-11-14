# AddBack From real data

Open file: 

    r selected_run_158_999_eliadeS2.root

Navigate to AddbAck folder

    _file0->cd("AddBack")

Run script
    
    GetAddBack(mFoldSpecSum_1)

Exit root and move file

    mv addbackspectra.root addback_run_158_999_eliadeS2.root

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

where 3 is a run number (can be any); 200 is the energy in keV; and 10 is the serverID for sim. Then:

    cd /eliadedisks/simul/selector_dmitry

and use 
    
    ./run_me_sim.sh 3 3 100 1500

the increment is set to 100; modify if needed.

Run:

    addback_run.sh 3 3 100 1500

It will run the following scripts:

    addback_me.C
    hconverter_ab.C

And will produce this type of files: 

    addback_run_3_100_eliadeS10.root

and converted in ascii in

    addback_run_3_100_eliadeS10

the best I was able to do up to now to calculate add back automatically is this

    ./addback_60Co_new.sh 1 4 800

It will give something like that on screen, addback factor still to be calculated manually from this 

    Fold 1	     0      0    1   1    800.00    2.601    4.742     31799    800.00    2.6   11431   1.824   1.823    1.000000   0.00

    Fold 2	     0      0    1   1    800.00    2.728    5.061     40018    799.93    2.7   13591   1.888   1.823    1.000089   0.00

    Fold 3	     0      0    1   1    800.00    2.738    5.103     40605    799.92    2.7   13711   1.906   1.823    1.000097   0.00

    Fold 4	     0      0    1   1    800.00    2.738    5.106     40623    799.92    2.7   13713   1.907   1.823    1.000097   0.00
