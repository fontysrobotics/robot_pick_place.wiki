##What does Building a package means in ROS?

[Packages](http://wiki.ros.org/Packages) are the way in which software is organized in ROS. Once built, its nodes get subscribed to the ROS master, therefor any running node can subscribe or request functionalities from the package's running nodes. Some packages are available by default in ROS (it varies with the ROS version) and others can be built (installed) in order to provide their capabilities or to consume the capabilities of other running nodes  (topics, services, etc. exposed by their running nodes).

##Building the robot_pick_place package

For building the robot_pick_place package in ROS, you can follow one of the two following methods: 

###clone the repository from your **terminal** typing the following:

```
//make sure you have sourced the correct setup.bash file for your ROS distribution already.

//make sure you have all dependencies (TF and MoveIt) installed.

//go to your workspace src space
cd /path/to/your/catkin_ws/src

//Clone the robot_pick_place repository.
git clone -b indigo-devel https://github.com/fontysrobotics/robot_pick_place.git

//now build
catkin_make
```
###Download the Package from Github
It is always possible to download the package from github and install it in your catkin_ws/src folder, then, in your terminal:

```
//go to your workspace src space
cd /path/to/your/catkin_ws/src

//build robot_pick_place by typing in your terminal
catkin_make
```

After following either of the two previous methods, remember to always source your setup.bash file.

```
//in another terminal go to your catkin_ws/devel folder
cd /path/to/your/catkin_ws/devel

//source your .bash file
/path/to/your/catkin_ws/devel/setup.bash
```