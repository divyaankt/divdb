add_library(libdivdb libdivdb.cpp)
add_library(divdb::libdivdb ALIAS libdivdb)

set_target_properties(
    libdivdb
    PROPERTIES OUTPUT_NAME divdb
)

target_compile_features(libdivdb PUBLIC cxx_std_17)

target_include_directories(
    libdivdb
    PUBLIC
        $<INSTALL_INTERFACE:include> 
        $<BUILD_INTERFACE:${CMAKE_SOURCE_DIR}/include>
    PRIVATE 
        ${CMAKE_SOURCE_DIR}/src/include
)

include(GNUInstallDirs)
install(TARGETS libdivdb
    EXPORT divdb-targets
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

install(
    DIRECTORY ${PROJECT_SOURCE_DIR}/include
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

install(
    EXPORT divdb-targets
    FILE divdb-config.cmake
    NAMESPACE divdb::
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/divdb
)