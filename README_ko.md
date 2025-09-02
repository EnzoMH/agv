# AGV-OTA (ROS Noetic)
이 저장소는 AGV ROS Noetic 패키지들을 포함합니다. "main" 브랜치는 AGV-OTA의 최신 버전입니다.

![AGV 이미지](https://github.com/inomuh/agv/blob/main/images/agv_gazebo.png)

- agv_description: AGV의 urdf 및 mesh 파일들을 포함하는 서브 패키지입니다.
- agv_simulation: AGV 시뮬레이션에 필요한 패키지 및 launch 파일들을 포함하는 서브 패키지입니다.
- agv_slam: slam_gmapping launch 파일들을 포함하는 서브 패키지입니다.
- agv_navigation: 네비게이션 launch 및 config 파일들을 포함하는 서브 패키지입니다.
- (신규) agv_multirobot: AGV-OTA 멀티로봇 애플리케이션 파일들을 포함하는 서브 패키지입니다.


### 다른 AGV ROS 패키지들:
https://github.com/inomuh/agvpc_ros

https://github.com/inomuh/agvsim_v1_ros

https://github.com/inomuh/agvpc_ros2

https://github.com/inomuh/agvsim_v2_ros

실행 명령어:
-----------
### 주의사항 !!!
launch 명령어를 사용하기 전에, ~/agv/agv_description/meshes/OTAv07_meshes/OTA-v0.7.tar.xz 파일의 압축을 해제해야 합니다.

-------------------------------------------------------------------------------------------------------------
Gazebo 실행:

    $ roslaunch agv_simulation agv_gazebo_emptyworld.launch

Gazebo (창고 맵) 실행:

    $ roslaunch agv_simulation agv_gazebo_depo.launch

단독 Rviz 실행:

    $ roslaunch agv_simulation agv_rviz_standalone.launch
    
Rviz (Gazebo와 함께) 실행:

    $ roslaunch agv_simulation agv_rviz.launch
    
SLAM 매핑 실행 (Gazebo 및 RViz와 함께 실행되어야 함):

    $ roslaunch agv_slam agv_slam.launch
    
네비게이션 실행:

    $ roslaunch agv_navigation agv_navigation.launch


![AGV 네비게이션 이미지](https://github.com/inomuh/agv/blob/main/images/agv_nav_goal.png)
    
-----------------------------------------------------------------------------------------------------------------------
요구사항:
--------
- "joint_state_publisher"가 작동하려면, "joint_state_publisher_gui" 패키지가 컴퓨터에 다운로드되어야 합니다.

        $ sudo apt update && sudo apt install ros-noetic-joint-state-publisher-gui
        
- "joint_state_controller"가 작동하려면, "joint_state_controller_gui" 패키지가 컴퓨터에 다운로드되어야 합니다.

        $ sudo apt install ros-noetic-ros-controllers
        
- SLAM이 작동하려면, "slam_gmapping" 패키지가 워크스페이스에 다운로드되어야 합니다.
        
        $ cd ~/catkin_ws/src && git clone https://github.com/ros-perception/slam_gmapping.git -b melodic-devel
        
- 센서들이 제대로 작동하려면, "gazebo_ros_pkgs" 파일들이 컴퓨터에 다운로드되어야 합니다.

        $ sudo apt-get install ros-noetic-gazebo-ros-pkgs
        
- 네비게이션 도구들이 제대로 작동하려면, "ros-navigation" 파일들이 컴퓨터에 다운로드되어야 합니다.

        $ sudo apt-get install ros-noetic-ros-navigation
        
- 멀티로봇 애플리케이션이 제대로 작동하려면, "robot_state_publisher" 패키지가 워크스페이스에 다운로드되어야 합니다.
        
        $ cd ~/catkin_ws/src && git clone https://github.com/rhaschke/robot_state_publisher -b noetic-devel
        
-------------------------------------------------------------------------------
변경 이력:
----------
업데이트 v1.0 - 07.12.20
---------------------
- 첫 번째 버전

업데이트 v1.1 - 07.01.21
---------------------
- "agv_multirobot" 서브패키지와 함께 AGV-OTA 멀티로봇 기능 추가.
- 일부 버그 수정.

- 멀티로봇 실행:

        $ roslaunch agv_multirobot agv_multirobot.launch
        
![AGV-멀티로봇 이미지](https://github.com/inomuh/agv/blob/v1.1/images/agv_multirobot.png)

- AGV-OTA 멀티로봇의 기본 애플리케이션:

        $ rosrun agv_multirobot multi_move.py
        
업데이트 v1.1.1 - 07.01.2021
---------------------------
- "tf_prefix" 및 "robot_state_publisher"에 관한 "agv_multirobot" 서브패키지의 버그 수정
- 멀티로봇 애플리케이션이 제대로 작동하려면, "robot_state_publisher" 패키지가 워크스페이스에 다운로드되어야 합니다.
        
        $ cd ~/catkin_ws/src && git clone https://github.com/rhaschke/robot_state_publisher -b noetic-devel

