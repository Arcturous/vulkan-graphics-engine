cmake_minimum_required(VERSION 4.2.0)

# Name of the whole project
project(MyEngine VERSION 0.1 LANGUAGES CXX)

# Set modern C++ standard
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Enable folders in Visual Studio / IDEs
set_property(GLOBAL PROPERTY USE_FOLDERS ON)

# Add subdirectories (engine library + sample app)
add_subdirectory(engine)
add_subdirectory(app)
