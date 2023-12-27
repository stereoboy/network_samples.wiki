## References
* https://github.com/ros2/demos/blob/galactic/action_tutorials/action_tutorials_cpp/CMakeLists.txt


## Run
```
colcon build --symlink-install
source ./install/setup.bash

ros2 run netperf_cpp talker_cpp

ros2 run netperf_cpp listener_cpp
```
```
ros2 run netperf_cpp listener_cpp & ros2 run netperf_cpp talker_cpp
```
## Trouble Shootings
* `DeprecationWarning: pkg_resources is deprecated as an API. See https://setuptools.pypa.io/en/latest/pkg_resources.html`
  * https://robotics.stackexchange.com/questions/103923/ros2-foxy-deprecationwarning-pkg-resources-is-deprecated-as-an-api
  * `pip3 install setuptools==58.2.0`