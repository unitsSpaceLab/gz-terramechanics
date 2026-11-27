cmake_minimum_required(VERSION 3.10)
project(gz_terramechanics)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

find_package(gz-sim REQUIRED)
find_package(gz-plugin REQUIRED COMPONENTS register)
find_package(gz-transport REQUIRED)
find_package(gz-msgs REQUIRED)
find_package(yaml-cpp REQUIRED)
find_package(OpenMP REQUIRED)

add_library(TerramechanicsSystem MODULE 
  src/TerramechanicsSystem.cc
)

target_include_directories(TerramechanicsSystem PRIVATE 
  ${CMAKE_CURRENT_SOURCE_DIR}/include
)

target_link_libraries(TerramechanicsSystem PRIVATE
    gz-sim::gz-sim
    gz-plugin::register
    gz-transport::gz-transport
    gz-msgs::gz-msgs
    yaml-cpp
    OpenMP::OpenMP_CXX
)

install(TARGETS TerramechanicsSystem
  LIBRARY DESTINATION lib
)

install(DIRECTORY config/
  DESTINATION share/${PROJECT_NAME}/config
)
