sudo apt-get install ros-kinetic-web-video-server



rosrun web_video_server web_video_server _port:=29090

OR:



roscd web_video_server 
mkdir launch 
gedit web_video.launch
<launch>
  <node pkg="web_video_server" type="web_video_server" name="web_video_server_1" output="screen">
    <param name="port" type="int" value="18080" />
    <param name="address" type="string" value="127.0.0.1" />
    <param name="server_threads" type="int" value="1" />
    <param name="ros_threads" type="string" value="2" />

    <param name="width" type="int" value="1280" />
    <param name="height" type="int" value="1080" />
    <param name="quality" type="int" value="90" />
    <param name="height" type="int" value="1080" />

  </node>
</launch>

Run it:

roslaunch web_video_server web_video.launch

http://127.0.0.1:18080/



http://localhost:18080/stream_viewer?topic=/webcam/image_raw

Detail see:

http://wiki.ros.org/ros_web_video