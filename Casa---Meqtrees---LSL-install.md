A leg-up to install things that you'll need:

##### Install main packages
sudo apt-get install python-h5py python-numpy python-scipy python-virtualenv python-matplotlib    libreadline-dev cmake flex bison liblapack-dev libblas-dev libcfitsio3-dev libfftw3-dev libhdf5-serial-dev hdf5-tools ipython scons libboost-python-dev libqdbm-dev python-qt4 libblitz-dev python-qwt5-qt4 curl
wcslib-dev libwcs4 boost-python python-boost

##### Install AIPY, PyFITS, etc
curl https://raw.github.com/pypa/pip/master/contrib/get-pip.py | python
sudo pip install astlib
sudo pip install pyfits==3.0.11
sudo pip install aipy


##### (old?) meqtrees install
latest and greatest meqtrees can be got from svn:
svn co https://svn.astron.nl/MeqTrees/trunk/Timba
svn co https://svn.astron.nl/Purr/trunk/Purr
svn co https://svn.astron.nl/Tigger/trunk/Tigger
svn co https://svn.astron.nl/casarest/trunk/casarest
svn co https://wiki.oerc.ox.ac.uk/svn/oskar2/releases/current oskar2

wget ftp://ftp.atnf.csiro.au/pub/software/wcslib/wcslib.tar.bz2
wget https://pyrap.googlecode.com/files/pyrap-1.1.0.tar.bz2
wget https://casacore.googlecode.com/files/casacore-1.5.0.tar.bz2

##### casacore
wget https://casacore.googlecode.com/files/casacore-1.5.0.tar.bz2

mkdir build
cd build/
cmake -DUSE_HDF5=OFF -DUSE_FFTW3=ON ../
make -j12

#####oskar2

svn co https://wiki.oerc.ox.ac.uk/svn/oskar2/releases/current oskar2
cd oskar2/
mkdir build
cd build/
cmake ../
make -j12

##### wcslib

wget ftp://ftp.atnf.csiro.au/pub/software/wcslib/wcslib.tar.bz2
tar -xf wcslib.tar.bz2
cd wcslib-4.17/
./configure
sudo mkdir /usr/local/share/man/man1
make -j12


#####casarest
svn co https://svn.astron.nl/casarest/trunk/casarest

sudo cp /home/dprice/install/casapy-4/include/casa/imageanalysis/ImageAnalysis.h /usr/local/include/casacore/images/Images/

mv release-1.2.1/ casarest-1.2.1
mkdir build
cd build
cmake -DLIB_EXTRA_SYNTHESIS=gfortran -DBUILD_ALL=1 ../
make -j12
sudo make install

copy over casarc to ~/.casarc and edit paths

#####pyrap

wget https://pyrap.googlecode.com/files/pyrap-1.1.0.tar.bz2
tar -xvf pyrap-1.1.0.tar.bz2
cd pyrap/
sudo ./batchbuild.py

meqtrees
--------

tar -xvf meqtrees.tar.gz
cd meqtrees/
Tools/Build/bootstrap_cmake release
cd build/release

vim ../README_build.txt
sudo apt-get install 

make -j12
sudo make install

##### libnova
wget http://downloads.sourceforge.net/project/libnova/libnova/v%200.15.0/libnova-0.15.0.tar.gz?r=http%3A%2F%2Fsourceforge.net%2Fprojects%2Flibnova%2Ffiles%2Flibnova%2F&ts=1372864439&use_mirror=superb-dca2

autoreconf --force --install
./configure
make
sudo make install
on MAC OS X -- need to brew install libtool, brew install automake, brew install autoconf, then autoreconf --force --install

#####lwa software library (LSL)

sudo pip install aipy
sudo python setup.py install

#####Install casacore/pyrap on Mac 10.8 notes
* Needed to wrap casacore Cmakelists with
which I resolved by wrapping the section starting at line 158 (where #Thread Support is tested) in the CMakeLists.txt file with  if(USE_THREADS) ... endif(USE_THREADS)
* Installed boost from source, brew did not work with boost.python
* Needed to edit pyrap's ./boostrap.sh:
def darwin_sdk(archlist=None):     if not archlist:         archlist = 'i386'     import platform             devpath = { "4" : "/Developer/SDKs/MacOSX10.4u.sdk",                 "5" : "/Developer/SDKs/MacOSX10.5.sdk",                 "6" : "/Developer/SDKs/MacOSX10.6.sdk",                 "7" : "/Developer/SDKs/MacOSX10.7.sdk",                 "8" : "/Volumes/Storage/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.8.sdk",                  }     version = platform.mac_ver()[0].split(".")     if version[0] != '10' or int(version[1]) < 4:         print "Only Mac OS X >= 10.4 is supported"         sys.exit(1)     sdk = string.join([""]+archlist.split(","), " -arch ")     sdk += " -isysroot %s" % devpath[version[1]]     return (string.join(version[:2],"."), sdk)
* Finally needed to tell it where lgfortran was:
sudo ./batchbuild.py --f2c=/usr/local/Cellar/gfortran/4.7.2/gfortran/ 