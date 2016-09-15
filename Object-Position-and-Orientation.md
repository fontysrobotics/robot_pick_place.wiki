##The PublishPickablePose Service
It is a [service](http://wiki.ros.org/Services) that can be used with any ROS supported programming language. It wraps the ROS implementation of the [TF package](http://wiki.ros.org/tf), facilitating to the users the implementation of it with their own computer vision solution.

###PublishPickablePose Service Format
The format used for this service fulfills ROS requirements.

```
float64 x_position
float64 y_position
float64 z_position
float64 yaw_angle
float64 roll_angle
float64 pitch_angle
string tf_link
---
bool is_published
```
Where:
  * The **x_position**, **y_position** and **z_position** correspond to the position of the detected object in Cartesian geometry (coordinates) and **must be always provided by the user**. 
  * The **yaw_angle**, **roll_angle** and **pitch_angle** correspond to the **orientation in radians** of the detected object in Cartesian geometry (coordinates), **for simple pick and place tasks on top of a flat and horizontal surface the user can provide the yaw_angle only**.
  * The tf_link correspond to the name of the TF link that will be assigned to the object in the TF three, **if the user has always single objects to pick and place, then, it is recommended to not provide the tf_link, it is meant for use cases where there are several objects to be picked in an specific priority order**.
     1. **Note:** the **tf_link** follows the naming convention: "pickable_link00", "pickable_link01",... "pickable_link99", be aware that the " " (cotes) are not part of the tf_link name, they are provided in this example just to indicate that the tf_link is a [string](http://www.cplusplus.com/reference/string/string/) (for most programming languages, string follows the same convention of test between cotes).
  * The is_published parameter correspond to the Boolean answer returned by the PublishPickablePose service, where it returns true if the TF information of the detected object is successfully published.

Note: **float64** is the ROS cross programming message representation of **double**.

##Using the PublishPickablePose Service in C++.
Below is the needed lines of code to successfully subscribe your computer vision solution (Client) to the PublishPickablePose service.

Note: It is assumed that your computer vision solution is [ROS compatible](http://wiki.ros.org/ROS/Introduction) (the client solution (node) must be connected to the ROS master).

###Adding the PublishPickablePose to the c++ ROS Client.
```
#include "robot_pick_place/PublishPickablePose.h"
```
  Note: you must have `#include <ros/ros.h>` included in your client and you must have created the robot_pick_place package as described in the wiki page building the robot_pick_place package.
###Creating the c++ ROS Service Client.
```
ros::NodeHandle n;
ros::ServiceClient client = n.serviceClient<robot_pick_place::PublishPickablePose>("publish_pickable_pose");
```
###Requesting the PublishPickablePose Service (c++)
After your Client has detected the object, you can publish its coordinates position and orientation as shown below:
```
robot_pick_place::PublishPickablePose srv;
                
srv.request.x_position = x_detected_position;
srv.request.y_position = y_detected_position;
srv.request.z_position = z_detected_position;//most likely it is the height of the surface + half the height of the object.
srv.request.yaw_angle = yaw_detected_angle;//This value must be in radians.
                
if (client.call(srv)){
   ROS_INFO("The service is successfully called");
}
else{
   ROS_ERROR("Failed to call service publish_pickable_pose");
}
```
###Note
The pickable_pose_publisher_server node must be running.

you can run the pickable_pose_publisher_server node in another terminal in this way:
```
rosrun robot_pick_place_master pickable_pose_publisher_server
```
**Add the pickable_pose_publisher_server to your launch file (recomended)**