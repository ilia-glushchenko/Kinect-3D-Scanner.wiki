Dependencies installation. Ubuntu 16.04

sudo apt-get install git ccache cmake checkinstall -y

git clone https://github.com/PointCloudLibrary/pcl.git 
git clone https://github.com/mariusmuja/flann.git 
git clone https://github.com/qhull/qhull.git 
git clone https://github.com/Kitware/VTK.git
wget -O boost_1_61_0.tar.bz2 https://sourceforge.net/projects/boost/files/boost/1.61.0/boost_1_61_0.tar.bz2/download && tar -xvf boost_1_61_0.tar.bz2 && rm boost_1_61_0.tar.bz2
wget -O eigen_3.2.9.tar.bz2 http://bitbucket.org/eigen/eigen/get/3.2.9.tar.bz2 && tar -xvf eigen_3.2.9.tar.bz2 && rm eigen_3.2.9.tar.bz2 

sudo apt-get install build-essential g++ python-dev autotools-dev libicu-dev build-essential libbz2-dev -y
sudo apt-get install openni* -y

sudo apt-get install libfontconfig1 mesa-common-dev libglu1-mesa-dev -y
wget http://download.qt.io/official_releases/qt/5.7/5.7.0/qt-opensource-linux-x64-5.7.0.run && chmod +x qt-opensource-linux-x64-5.7.0.run && sudo ./qt-opensource-linux-x64-5.7.0.run

#Note: change to -march=x86-64 in case of problems
CFLAGS="-march=native -O2 -pipe" 

sudo apt-get install nvidia-cuda-toolkit -y
cd flann && mkdir build && cd build && cmake .. && make -j9 && sudo checkinstall make install -j9

./bootstrap.sh --prefix=/usr/local && user_configFile=find $PWD -name user-config.jam && echo "using mpi ;" >> $user_configFile && n=cat /proc/cpuinfo | grep "cpu cores" | uniq | awk '{print $NF}' && sudo ./b2 --with=all -j $n install && sudo sh -c 'echo "/usr/local/lib" >> /etc/ld.so.conf.d/local.conf' && sudo ldconfig

cd eigen && mkdir build && cd build && cmake .. && make -j9 && sudo checkinstall make install -j9 && cd ../..

cd qhull && cd build && cmake .. && make -j9 && sudo checkinstall make install -j9 && cd ../..

sudo apt-get install libxt-dev -y
cd VTK && mkdir build && cd build && cmake -DVTK_QT_VERSION:STRING=5 -DQT_QMAKE_EXECUTABLE:PATH=/opt/Qt5.7.0/5.7/gcc_64/bin/qmake -DVTK_Group_Qt:BOOL=ON -DCMAKE_PREFIX_PATH=/opt/Qt5.7.0/5.7/gcc_64/lib/cmake/  -DBUILD_SHARED_LIBS:BOOL=ON .. && make -j9 && sudo checkinstall make install -j9 && cd ../..

cd pcl && mkdir build && cd build && cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo .. && make -j9 && sudo checkinstall make install -j9 && cd ../..
