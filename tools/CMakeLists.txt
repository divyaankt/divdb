add_executable(divdb divdb.cpp)
target_link_libraries(divdb PRIVATE divdb::libdivdb PkgConfig::libedit)

include(GNUInstallDirs)
install(
    TARGETS divdb
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)