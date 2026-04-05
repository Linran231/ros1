cmake_minimum_required(VERSION 2.8.3)
project(hello_world)

find_package(catkin REQUIRED COMPONENTS
  roscpp
  std_msgs
)

catkin_package(
)

include_directories(
  ${catkin_INCLUDE_DIRS}
)

# 编译发布者
add_executable(talker src/talker.cpp)
target_link_libraries(talker ${catkin_LIBRARIES})

# 编译订阅者
add_executable(listener src/listener.cpp)
target_link_libraries(listener ${catkin_LIBRARIES})