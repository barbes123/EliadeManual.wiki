# Use Andrei N. 

    git clone https://github.com/ZeEzTw/RootCalib.git

# Use Andrei P.

    git clone https://github.com/32-Byte/GammaSet.git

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
