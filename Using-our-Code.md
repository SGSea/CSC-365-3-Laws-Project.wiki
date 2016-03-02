At this point, you should have already downloaded everything needed to use our code. If not, please follow the instructions [here.](https://github.com/SGSea/CSC-365-3-Laws-Project/wiki/Preparing-to-Use-our-Code). Then download [guardbot.zip](https://github.com/SGSea/CSC-365-3-Laws-Project/blob/master/guardbot.zip) and the files from [vicos_ros](https://github.com/SGSea/CSC-365-3-Laws-Project/tree/master/vicos_ros) and [motion](https://github.com/SGSea/CSC-365-3-Laws-Project/tree/master/motion) into your package's src file.

Make all of the .py files executable, either by right-clicking on them and selecting "properties" or by entering the terminal (*ctrl* + *alt* + *T*) and entering the command **chmod +x file_name.py**

###To run your code from the terminal:

Enter the following commands:  
**source ~/.bashrc**  
**source ~/catkin_workspace/devel/setup.bash**  
**cd catkin_workspace**\*  
**catkin_make**  
**cd your_package/src**\*  
**roslaunch your_package changed.launch**   
\*replace *catkin_workspace* and *your_package* with the names of the workspace and package you created.

In a new terminal, you can follow the same steps and switch out the command  
**roslaunch your_package changed.launch**  
with  
**roslaunch your_package motion.launch**.
Though the **motion** package is not yet functional, the source code is still available for examination and modification.

 