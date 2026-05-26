rock_library(yanmar_4lv150
    SOURCES Dummy.cpp
    HEADERS Dummy.hpp)

rock_executable(yanmar_4lv150_bin Main.cpp
    DEPS yanmar_4lv150)
