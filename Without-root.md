- mkdir ~/Public
- mkdir ~/apps
- wget https://archive.org/download/zeromq_4.1.4/zeromq-4.1.4.tar.gz
- tar xf zeromq-4.1.4.tar.gz 
- wget https://download.libsodium.org/libsodium/releases/libsodium-1.0.13.tar.gz
- tar xf libsodium-1.0.13.tar.gz
- cd libsodium-1.0.13
- ./configure --prefix=$HOME/apps
- make && make check
- make install 
- cd .. && cd zeromq-4.1.4
- PKG_CONFIG_PATH=/home/as10656/apps/lib/pkgconfig ./configure --prefix /home/as10656/apps
- make
- export CFLAGS="-I$HOME/apps/include"
- export LDFLAGS="-I$HOME/apps/lib"
- export LD_LIBRARY_PATH="$HOME/apps/usr/local/lib:$HOME/apps/lib:$LD_LIBRARY_PATH"
- 

LDFLAGS="-L/home/as10656/apps/usr/local/lib -L/home/as10656/apps/lib" CFLAGS="-I/home/as10656/apps/usr/local/include -I/home/as10656/apps/include" pip install -e .
