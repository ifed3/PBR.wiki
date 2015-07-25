Work in Progress

Here are the steps to set up the server:

- Install git

sudo yum install git

- Build luabind (dependency for OSRM, not in repos for Amazon Linux)

git clone https://github.com/DennisOSRM/luabind.git

cd luabind

mkdir build

cd build

cmake ..

cd ~/luabind/build

sudo make install

- Install STXXL

git clone https://github.com/stxxl/stxxl.git

cd stxxl

mkdir build

cd build

cmake ..

make

sudo make install

- Build (taken from https://github.com/Project-OSRM/osrm-backend/wiki/Building-OSRM). All of the non-luabind dependencies are in the yum repos, so I installed from according to the doc. I just kind of installed everything that was there on the doc, here's a full list:

sudo yum install gcc-c++ cmake libxml2-devel stxxl-devel boost-devel boost-regex bzip2-devel libzip-devel protobuf-devel protobuf-lite protobuf-lite-devel lua.x86_64 lua-devel.x86_64 expat expat-devel tbb tbb-devel