## 1. Install packages
- sudo apt-get install libxml2-dev  libcurl4-openssl-dev libssl-dev libconfig++-dev libmicrohttpd-dev libz-dev libffi-dev libtool

## 2. Build libhttpserver
- cd ~
- git clone https://github.com/etr/libhttpserver
- cd libhttpserver
- make -f Makefile.cvs
- mkdir build
- cd build
- ../configure
- make
- make install
## 3. Build homeis
- cd ~
- mkdir homeisbuild 
- cd homeisbuild
- git clone https://github.com/jlola/homeis
- cd homeis
- autoreconf -fiv
- ./configure
- make
## 4. Install service
- cd ~
- mkdir homeis
- cp homeisbuild/homeis/src/homeisd homeis/homeisd
- cd homeis
- chmod +x homeisd #set homeisd executable 
- edit path to executable in file ~/homeisbuild/homeis/homeis.service
- cp ~/homeisbuild/homeis/homeis.service /etc/systemd/system
- register to autostart: systemctl enable homeis.service
