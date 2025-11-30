# Create an executable
add_executable(EngineTest
    src/main.cpp
)

# Link the engine library
target_link_libraries(EngineTest
    PRIVATE EngineCore
)
