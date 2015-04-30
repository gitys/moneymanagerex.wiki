First of all install bebugger:
sudo apt-get install gdb
Rebuild mmex in debug mode:
make clean
make CXXFLAGS='-g3 -fno-inline -O0 -std=c++11' all
Then run mmex under debugger:
gdb mmex
(gdb) run
