# EliadeSelector repository

    https://github.com/barbes123/EliadeSorting

(to update to the latest version go to EliadeSorting and _git pull_)

# LUTs repositories

## ELIADE

    https://github.com/barbes123/onlineEliade.git

## ELIFANT

    https://github.com/barbes123/onlineAnalysis.git 

## ELIGANT-TN 

    https://github.com/barbes123/onlineEligant.git




# Intallation of EliadeSorting

in the _home_ directory

    git clone https://github.com/barbes123/EliadeSorting 

Install nlohmann to alow json support

    sudo apt install nlohmann-json3-dev 


Add environmental variable (to .bashrc): 

    export ELIADE_LUT="$HOME/EliadeSorting" 

Compile the libraries in ~/EliadeSorting/lib 

    ./setup.sh X 

where X is version of g++, default 17)

Compile DelilaSelectorEliade.C in root shell
    
    .L DelilaSelectorEliade.C+

# Setting up the folder structure:

/eliadedisks/sX/root_files 		[for raw root  files]

/eliadedisks/sX/selector_files 	        [for analyzed files ]

cp -p ~/EliadeSorting/run/run_eliade/run_me.sh /eliadedisks/selector_files

cp -p ~/EliadeSorting/run/run_eliade/start_me.C /eliadedisks/selector_files

cp -p ~/EliadeSorting/.rootlogon.C ../eliadedisks/selector_files  

in start_me.C change the path to root_files:  string data_path = "/eliadedisks/sX/root_files"

## Example of running routing: 

 _./run_me.sh 245 245 999 999_ will analyze run 245 version 999 (which is full statistic)

 _./run_me.sh 227 245 999 999_ will analyze all runs from 227 up to 245 version 999 (which is full statistic) if file is missing it will skip

 _./run_me.sh 245 245 0 1_ will analyze run 245 version 0 an 1 and will create individual files

 _./run_me.sh 245_  will analyze run 245 version 0 (which is full statistic)

**Enjoy! **


_LUT_CONF.dat_

    #------------------------------------
    IsEliade        0        1
    #------------------------------------
    #coinc_name coinc_id gate_ps
    #------------------------------------
    #hpge_hpge 	11 	100000    [coinc HPGe vs HPGe, 11 - coincID and 100000 - coinc gate in ps, in our case 100 ns]
    #hpge_seg 	12 	100000 
    #hpge_bgo  	15 	20000     [anti-coinc HPGe vs ACS, 15 - coincID and 20000 - coinc gate in ps, in our case 20 ns]
    #labr_labr 	33 	4000      [coinc LaBr vs LaBr, 33 - coincID and 4000 - coinc gate in ps, in our case 100 ns]
    #labr_bgo  	35 	40000     [anti-coinc LaBr vs ACS, 35 - coincID and 40000 - coinc gate in ps, in our case 40 ns]
    #dee		177     1.5e5       [coinc de-e 177 - coincID and 1.5e5 - coinc gate in ps, in our case 150 ns]
    #labr_hpge 	13 	1.5e5     [coinc HPPGe vs LaBr, 13 - coincID and 1.5e5 - coinc gate in ps, in our case 150 ns]
    #labr_elissa 	37 	1.5e5   [coinc de-e vs LaBr, 37 - coincID and 1.5e5 - coinc gate in ps, in our case 150 ns]
    #labr_elissa 	17 	1.5e5   [coinc de-e vs HPGe, 17 - coincID and 1.5e5 - coinc gate in ps, in our case 150 ns]
    #------------------------------------
    #builder_parameters index value_ps

    #------------------------------------
    trg_det_type	9998	99      [trigger on a detetctor type, any of 99 or 3 or 1; for calibration put -1]
    #trg_domain 	9999 	900    [trigger on domain, inthis case trg_det_type should be -1]
    window_length 	1000 	1.5e5
    pre_window	1002	0
    rf_time	9995    4e5
    #------------------------------------
    #Extra procedures: 1-yes; 0-no
    #------------------------------------
    Time_Alignement 00	1
    reference_dom  9996    900
    UseFineTS	01     1
    Fold		02     0  
    #------------------------------------
    #reaction param
    #------------------------------------
    #beta      	1111 	0.024
    #------------------------------------
    #det_present 9997 1 3 5 7 17 99
    det_present 9997 3 99
    #------------------------------------
    #------------------------------------
    #addback_parameters index value
    #------------------------------------
    AB_distance     2000    10000
    addback_tree    2001    0
    #------------------------------------

## Starting Analysis
    
ssh to the analysis machine

navigate to the raw data folder:   

    cd /eliadedisks/sX/root_files

merge all the versions for the need runs

     ./merge_raw.sh 139 139

The results is a file run139_999_eliadeS7.root, '999' stand for the merged version

navigate to your analysis folder:

    cd /eliadedisks/sX/selector_name

Check _run_me_s7_cl33.sh_ to have correct LUTs associated, edited if needed. The LUTs are saved in: <pre>~/onlineEliade/LookUpTables/</pre>

run to check the sorting and the LUTs:

    ./run_me_s7_cl33.sh 139 

you will get this file a a result selected_run_139_0_eliadeS7.root. Check if it is okay and run the full statistic for (a) given runs(s)

    ./run_me_s7_cl33.sh 139 139 999 999
