cmake_minimum_required(VERSION 3.10)
project(adas_sim)

find_package(ament_cmake REQUIRED)

install(DIRECTORY launch worlds config urdf models scripts
  DESTINATION share/${PROJECT_NAME}
)

install(PROGRAMS
  scripts/odom_tf.py
  
  DESTINATION lib/${PROJECT_NAME}
)

ament_package()
