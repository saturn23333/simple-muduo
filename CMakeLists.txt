project(muduo)

include_directories(${CMAKE_SOURCE_DIR}/muduo)

aux_source_directory(. NET_SRC)

add_library(
    muduo
    ${NET_SRC}
)