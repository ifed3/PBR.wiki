Work in Progress

Here are the steps to set up the server:

1. Install git

[ec2-user@ip-10-10-0-80 ~]$ sudo yum install git

2. Build (taken from https://github.com/Project-OSRM/osrm-backend/wiki/Building-OSRM). There's some complication with dependencies, as luabind and luajit aren't in the yum repo on the Amazon operating system. So we'll have to build those from source, but the rest of them I installed from yum according to the doc. I just kind of installed everything that was there on the doc, here's a full list:

[ec2-user@ip-10-10-0-80 ~]$ yum install gcc-c++ cmake libxml2-devel stxxl-devel boost-devel boost-regex bzip2-devel libzip-devel protobuf-devel protobuf-lite protobuf-lite-devel lua.x86_64 lua-devel.x86_64 expat expat-devel tbb tbb-devel

Next step: following this doc to install luabind http://www.rasterbar.com/products/luabind/docs.html#building-luabind