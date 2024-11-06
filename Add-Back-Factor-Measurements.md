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

