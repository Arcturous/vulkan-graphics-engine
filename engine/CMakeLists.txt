# Create a library called EngineCore
add_library(EngineCore
    src/Engine.cpp
    # Add more source files here
)

# Let other targets use our public headers
target_include_directories(EngineCore
    PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/include
)

# Recommended compile options
target_compile_features(EngineCore PUBLIC cxx_std_20)
