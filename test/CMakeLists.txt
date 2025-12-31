add_executable(tests tests.cpp)
target_link_libraries(tests PRIVATE divdb::libdivdb Catch2::Catch2WithMain)
add_test(NAME tests COMMAND tests)