mate-terminal --working-directory="/home/wma/" --command  ./startCarema.sh


#! /bin/bash
while true; 
do ping -w 1 -c 1 192.168.1.1 >/dev/null 
ret=$? 
if [ $ret -eq 0 ] 
then printf "$prefix is up\n";
 break;
else 
	printf "$prefix is donw \n"
fi 
sleep 1;

done
echo "start carema"
source /home/wma/catkin_ws/devel/setup.bash


mate-terminal --working-directory="/home/wma/" --command  ./startWebsocket.sh
#! /bin/bash
while true; 
do ping -w 1 -c 1 192.168.1.1 >/dev/null 
ret=$? 
if [ $ret -eq 0 ] 
then printf "$prefix is up\n";
 break;
else 
	printf "$prefix is donw \n"
fi 
sleep 1;

done
sleep 20;

echo "start websocket server"


roslaunch rosbridge_server rosbridge_websocket.launch


USB camera
 mkdir -p ~/catkin_ws/src    
 cd ~/catkin_ws/src   
 catkin_init_workspace  
 cd ..  
 catkin_make  
 source devel/setup.bash

cd src  
git clone  https://github.com/bosch-ros-pkg/usb_cam.git usb_cam  
  
rosrun usb_cam usb_cam_node

