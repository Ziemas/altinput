add_library(ti_input SHARED demo.cpp joystick.cpp keyboard.cpp practice.cpp main.cpp)
target_link_libraries(ti_input SDL3::SDL3-static ti_conf detours hid -static gcc stdc++ winpthread -dynamic)
target_link_options(ti_input PRIVATE -static-libstdc++ -static-libgcc)
set_target_properties(ti_input PROPERTIES PREFIX "")
