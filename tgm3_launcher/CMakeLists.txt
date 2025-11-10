add_executable(ti_launcher main.cpp)
target_link_libraries(ti_launcher ti_conf -static gcc stdc++ winpthread -dynamic)
target_link_options(ti_launcher PRIVATE -static-libstdc++ -static-libgcc)
