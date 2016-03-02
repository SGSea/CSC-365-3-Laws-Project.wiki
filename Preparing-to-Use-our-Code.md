#Welcome to the CSC-365-3-Laws-Project wiki!


In order to run the code, you will need to create a catkin workspace ([here](http://wiki.ros.org/catkin/Tutorials/create_a_workspace)) and a catkin package ([here](http://wiki.ros.org/ROS/Tutorials/catkin/CreatingPackage)). We recommend naming these in a way that indicates their contents.

To use the code for our project, you will need several packages. Please make use of the following download dialogue in your Linux terminal. You will want to be inside the src file of your package!

###This is for the code in warn.py     
sudo apt-get -y install python-pip    
pip install pyttsx   

###The following is the dialogue to download cob_people_perception and sound_play   
cd && mkdir -p catkin_ws/src && cd catkin_ws/src && catkin_init_workspace && cd..   
catkin_make && cd src   
git clone https://github.com/ipa-rmb/cob_people_perception.git   
git clone https://github.com/ipa-rmb/cob_perception_common.git   
git clone https://github.com/ros-drivers/audio_common.git    
git clone https://github.com/ros-drivers/openni_launch.git    
cd .. && source devel/setup.bash   
rosdep install --from-path src/ -y -i   
catkin_make -DCMAKE_BUILD_TYPE="Release"   

###Now that you have the packages you need, please follow these steps to run the code.   

####On your turtlebot:   
roslaunch openni_launch openni.launch    

####On your pc:   
roslaunch cob_people_detection people_detection.launch   
~or   
roslaunch cob_people_detection people_detection using_nodelets:=true   
~followed by    
rosrun cob_people_detection people_detection_client   

The people_detection_client has the following options:   
1 - capture face images   
2 - update database labels   
3 - delete database entries   
4 - load recognition model (necessary if new images/persons were added to database   
5 - activate/deactivate sensor message gateway   
6 - get detections   
q - Quit  
You may use these options to create a database of authorized individuals.  


