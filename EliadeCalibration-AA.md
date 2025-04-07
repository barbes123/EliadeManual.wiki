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


