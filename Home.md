1. What Is robot_pick_place?
2. What Is robot_pick_place For?
3. What Problem Does robot_pick_place Solve?
4. How Does robot_pick_place Accomplish Its Goals?


##What Is robot_pick_place?
Is a cross manipulator industrial robot architecture build on top of ROS (Robot Operating System) that uses the existing ROS functionalities as MoveIt and TF to perform pick and place tasks.

###History of robot_pick_place
robot_pick_place evolved out of the lack of Industries implementing ROS solutions. The Fontys Mechatronics and Robotics department is developing Industrial ROS solutions that developed an specific tasks, those solutions were not close to the real tasks that manipulators industrial robots perform in a production line. Since 2016 The Fontys Mechatronics and Robotics department is engaged in the development of robot_pick_place that will demonstrate the capabilities of ROS in an Industrial environment. 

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
Production companies have plenty of repetitive tasks, some of those tasks are already performed by industrial robots as shown in the figure for the Automotive Industry.

![Example of Industrial Robots in the Automotive Industry. Picture taken from the website:http://www.magoda.com/technology/are-other-industries-robotics-ready-like-manufacturing-and-construction/](https://raw.githubusercontent.com/fontysrobotics/robot_pick_place/master/Images/Robot%20Integration.jpg)

As it is shown in the image above, the robots used in that particular example are all from the same brand, this is not a problem for the automotive industry, but there are many companies where the manufactured products change constantly in the production line while having repetitive tasks for each manufactured product. The constantly change in the production lines makes difficult for this industries to consider a robotic automation, this is because an industrial robot needs to be trained (programmed) to do a specific task.

There are industrial robots for different tasks that differ in amount of joints, precision, speed, weight that can be lifted, price, etc. But there are use cases where a company needs to reprogram an industrial robot for performing a new task (for a different product), training it might take a few hours or in some cases a few minutes. Each industrial robot brand has its own way of training its robots (user interface) and in some cases each brand let's users save the tasks performed by the robots so if it needs to be performed in the future, then there is no need for retraining. So, whats the problem that robot_pick_place is solving?.

**What about if a company needs to automate different repetitive tasks, where new tasks could be totally different than the previous ones (different products) and, for this company, it might be more costly effective having different industrial robot configurations.**, then this company is "forced" to buy single branded robots that might fit for all the different configuration requirements, reducing the training time (down time). But, **what if this company can use robots from different brands while spending the same amount of time training them?**. The robot_pick_place architecture takes advantage of the cross robot communication protocols build in ROS to prove how could it be used for different industrial robots while providing an easy to use cross industrial robot pick and place solution.

##How Does robot_pick_place Accomplish Its Goals?
The robot_pick_place does this by:
  * Providing ROS services to subscribe the computer vision solution and the industrial robot model.
  * Using the ROS TF package for communication of the objects to pick and robots joint positions and orientations.
  * Using ROS MoveIt package to control the industrial robots movements.
  * Giving several documented examples with different industrial robots.
  * Creating a bridge between ROS industrial packages and the Industrial pick and place day to day challenges.
