Welcome to the NanoPCT4catdnncamera wiki!

**第一步：安装 OpenCV**

su -

cd /root/

git clone https://github.com/friendlyarm/install-opencv-on-friendlycore

cd install-opencv-on-friendlycore

./install-opencv.sh

cp examples/cv-env.sh /usr/bin/



**第二步：编译并执行**

`` g++ -ggdb -O3 catdnncamera.cpp -o camera `pkg-config --cflags --libs /usr/local/lib/pkgconfig/opencv.pc` ``

. setqt5env

./camera


