# This module is included by the Bok root build.
set(sources
    prs/bubble.cpp
    prs/production_rule.cpp
    prs/simulator.cpp
    prs/synthesize.cpp
)
add_library(bok_prs STATIC ${sources})
target_include_directories(bok_prs PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_link_libraries(bok_prs PUBLIC bok_sch bok_phy bok_boolean bok_common)

if(BUILD_TESTING)
    set(test_sources
        tests/bubble_test.cpp
        tests/calendar_queue_test.cpp
        tests/helpers.cpp
        tests/production_rule_test.cpp
        tests/simulator_test.cpp
        tests/synthesize_test.cpp
    )
    if(test_sources)
        add_executable(bok_prs_test ${test_sources})
        target_include_directories(bok_prs_test PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/tests")
        target_link_libraries(bok_prs_test PRIVATE bok_prs bok_interpret_prs bok_interpret_boolean bok_parse_prs bok_parse_spice bok_parse_dot bok_parse_expression bok_parse_bok bok_parse bok_sch bok_phy bok_boolean bok_common GTest::gtest_main)
        add_test(NAME prs COMMAND bok_prs_test)
    endif()
endif()
