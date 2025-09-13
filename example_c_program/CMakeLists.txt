cmake_minimum_required(VERSION 3.10) # Specify minimum CMake version

project(MyProject CXX) # Define project name and language

set(CMAKE_CXX_STANDARD 17) # Set C++ standard (e.g., C++17)
set(CMAKE_CXX_STANDARD_REQUIRED ON) # Make the C++ standard required

add_executable(MyProject main.cpp) # Create an executable target