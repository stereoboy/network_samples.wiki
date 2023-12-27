```
colcon build --symlink-install
source ./install/setup.bash

ros2 run netperf_cpp talker_cpp

ros2 run netperf_cpp listener_cpp
```