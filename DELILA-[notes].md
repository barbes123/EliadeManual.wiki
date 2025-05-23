check logs

/tmp/daqmw

[EneStation](https://github.com/aogaki/EneStation)

for s9 (gate) run.py -M 20m eliade.xml -M 2m (2MB) is the defaultvalue

if this error

run.py: cannot kill current running omniNames: Operation not permitted

kill omniNames


before going local-global check SYNC_SLAVE (you also have scripts in EliadeFilters repo)


run.py -cl local.xml


sometime to recompile the components, reader:

cd ~/DELILA/Components/ReaderPHA

make clean

make

sudo make install


***


/eos/eliade/s2/root_files


***

/home/eliade/root/lib 
add this into /etc/ld.so.conf.d/daqmw.conf

sudo ldconfig