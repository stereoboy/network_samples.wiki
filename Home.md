Welcome to the network_performance wiki!

## Performance of transferring np.zeros((640, 480, 4), dtype=np.uint8)
 
| Name | On the Same Machine | Within The Local Network|
| ---- | ------------------- | ------------------------|
| tcp socket|    300+  hz    |  11 ~ 14 hz             |
| rospy|     117 ~ 119 hz    |        0.6 ~ 0.8 hz     |
|socketio|  25 ~ 33 hz       |   8 - 10 hz             |
| websocket|  146 ~ 160 hz   |    13 ~ 14 hz           |