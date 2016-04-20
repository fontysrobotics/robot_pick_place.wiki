1. What Is robot_pick_place?
2. What Is robot_pick_place For?
3. What Problem Does robot_pick_place Solve?
4. How Does robot_pick_place Accomplish Its Goals?


##What Is robot_pick_place?
Is a cross manipulator industrial robot architecture build on top of ROS (Robot Operating System) that uses the existing ROS functionalities as MoveIt and TF to perform pick and place tasks.

###History of robot_pick_place
robot_pick_place evolved out of the lack of Industries implementing ROS solutions. The Fontys Mechatronics and Robotics department is developing Industrial ROS solutions that developed an specific tasks, those solutions were not close to the real tasks that manipulators industrial robots perform in a production line. Since 2016 The Fontys Mechatronics and Robotics department is engage in the development of robot_pick_place that will demonstrate the capabilities of ROS in an Industrial environment. 

##What Is robot_pick_place For?
Its main purpose is to demonstrate how ROS can be used to facilitate reprogramming and reusability of any manipulator industrial robot that is ROS compatible in an Industrial environment.

robot_pick_place is designed to do the following:
  * Demonstrate ROS Industrial capabilities.
  * Give example of ROS Industrial implementations with different industrial robots.
  * Facilitate the implementation and development of ROS Industrial solutions.
  * Facilitate the reusability of existing industrial computer vision solutions, adding to them the ROS 
    capabilities needed.
  * Developed pick and place task with any ROS compatible manipulator industrial robot.

##What Problem Does robot_pick_place Solve?
Each manipulator industrial robot brand, has its own user interface to let user's train (program) their robots to perform specific tasks, each training doesn't take more than a few hours, which make them ideal for big companies with well defined production lines like in the automotive industry.

For medium companies, that their produced products change constantly, this training could bring a down time for their production processes, if they have different robots that need to be trained 