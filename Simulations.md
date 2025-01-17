Machine:

    eliade@eliade5:/eliadedisks/simul/root_files

Time Sorting:

    cp -p ~/onlineEliade/tools/SimTools/sort_AppsSim_0.cpp 10M_unshielded_800keV

and run script:

    root sort_AppsSim_0.cpp

Alternatively:

     root ~/onlineEliade/tools/SimTools/sort_AppsSim_0.cpp

In /eliadedisks/simul/root_files: 
    
    ln -s 10M_unshielded_100keV/sorted_AppsSim_0.root run3_100_eliadeS10.root

Pyhton script _run_time_sort.py_ runs this command, copy it from ~/onlineEliade/tools/AddBackSimTools to your folder and run, provide run number.

    ~/onlineEliade/tools/AddBackSimTools/run_time_sort.py 7


In /eliadedisks/simul/selector_files: 
    
     ./run_me_sim.sh 3 3 100 100

or 
  ./run_me_sim.sh 3 3 100 1500

modify _dvol_ in _run_me_sim.sh_ to match the energy step of sim