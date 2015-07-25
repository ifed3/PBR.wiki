Work in Progress

Here are the steps to set up the server:

### Install git

sudo yum install git

### Install most OSRM dependencies

sudo yum install gcc-c++ cmake libxml2-devel stxxl-devel boost-devel boost-regex bzip2-devel libzip-devel protobuf-devel protobuf-lite protobuf-lite-devel lua.x86_64 lua-devel.x86_64 expat expat-devel tbb tbb-devel

### Build luabind (dependency for OSRM, not in repos for Amazon Linux)

cd

git clone https://github.com/DennisOSRM/luabind.git

cd luabind

mkdir build

cd build

cmake ..

cd ~/luabind/build

sudo make install

### Install STXXL

cd

git clone https://github.com/stxxl/stxxl.git

cd stxxl

mkdir build

cd build

cmake -DBUILD_STATIC_LIBS=ON ..

make

### Install OSMPBF

cd

git clone https://github.com/scrosby/OSM-binary.git

cd OSM-binary

cmake .

sudo make install

### Install OSRM (finally!)

cd

git clone https://github.com/Project-OSRM/osrm-backend.git

cd osrm-backend

mkdir build

cd build

cmake -DSTXXL_LIBRARY=/home/ec2-user/stxxl/build/lib/libstxxl_debug.a -DSTXXL_INCLUDE_DIR=/home/ec2-user/stxxl/build/include ..


### Download OSM Extract

cd

mkdir osm-extracts

cd osm-extracts

wget https://s3.amazonaws.com/metro-extracts.mapzen.com/chicago_illinois.osm.pbf

### Replace Car profile with default bike profile

cd ~/osrm-backend

rm profile.lua

ln -s profiles/bicycle.lua profile.lua

### Extract

./build/osrm-extract ~/osm-extracts/chicago_illinois.osm.pbf

### Prepare
./build/osrm-prepare ~/osm-extracts/chicago_illinois.osrm

### Run routing engine in screen session
screen -S server
./build/osrm-routed ~/osm-extracts/chicago_illinois.osrm
