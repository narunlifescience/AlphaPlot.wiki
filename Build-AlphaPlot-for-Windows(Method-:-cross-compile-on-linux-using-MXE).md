MXE is a version of MinGW that has been compiled on Linux and acts as a cross-compilation environment targeting the Windows operating system. More details can be found at http://mxe.cc/

* Install all dipendancies required for MXE according to your linux distro as described here http://mxe.cc/#requirements
* download current version of MXE(lets use the home directory $HOME)
    cd ~
    git clone https://github.com/mxe/mxe.git
    cd mxe
* Install dependancies required by Alphaplot(this may take some time)
    make qt gsl zlib muparser
* Create a symbolic link of MXE version of qmake(qt4) & minGW and copy it to /bin directory     
Note:Qt 4 is in the "qt" subdirectory. Qt 5 is in the "qt5" subdirectory (use QT4)
    sudo ln -sf ~/mxe/usr/i686-w64-mingw32.static/qt/bin/qmake /bin/mxe-qmake-qt4
    sudo ln -sf ~/mxe/usr/BIN/i686-w64-mingw32.static-g++ /bin/i686-w64-mingw32.static-g++
    sudo ln -sf ~/mxe/usr/BIN/i686-w64-mingw32.static-gcc-ar /bin/i686-w64-mingw32.static-gcc-ar
* download QWT5 sources from https://sourceforge.net/projects/qwt/files/qwt/5.2.1/
* unpack, edit qwtconfig.pri & comment out the following lines
    #CONFIG += thread
    #CONFIG += QwtDll
* open terminal, get in to qwt5 directory & start build
    mxe-qmake-qt4
    make
* download qwtplot3d sources from 