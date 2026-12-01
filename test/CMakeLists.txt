include(FetchContent)

FetchContent_Declare(
    Catch2
    GIT_REPOSITORY https://github.com/catchorg/Catch2.git
    GIT_TAG        v3.13.0
)
FetchContent_MakeAvailable(Catch2)

# Mark Catch2's headers as SYSTEM so third-party warnings (notably
# Clang's -Wdouble-promotion firing inside catch_matchers_impl.hpp's
# float-vs-double comparison helpers) do not break our builds under
# -Werror. CMake 3.25 added a SYSTEM keyword to FetchContent_Declare
# that would do this declaratively; the project floor is still 3.24,
# so we move INTERFACE_INCLUDE_DIRECTORIES into
# INTERFACE_SYSTEM_INCLUDE_DIRECTORIES manually post-MakeAvailable.
get_target_property(_catch2_includes Catch2 INTERFACE_INCLUDE_DIRECTORIES)
if(_catch2_includes)
    set_target_properties(Catch2 PROPERTIES INTERFACE_INCLUDE_DIRECTORIES "")
    target_include_directories(Catch2 SYSTEM INTERFACE ${_catch2_includes})
endif()

list(APPEND CMAKE_MODULE_PATH ${catch2_SOURCE_DIR}/extras)
include(Catch)

# --- Unit tests ---
# One test executable per public header, matching kdtree's layout.
set(POPC_TEST_TARGETS
    test_cluster
    test_dataset
    test_popc
    test_bitpacked_kmeans
)

foreach(tgt IN LISTS POPC_TEST_TARGETS)
    add_executable(${tgt} ${tgt}.cpp)
    target_link_libraries(${tgt} PRIVATE popc::popc Catch2::Catch2WithMain)
    target_compile_options(${tgt} PRIVATE ${POPC_WARNING_FLAGS} ${POPC_SANITIZE_FLAGS})
    target_link_options(${tgt}    PRIVATE ${POPC_SANITIZE_FLAGS})
    catch_discover_tests(${tgt})
endforeach()

# --- CLI integration / E2E tests ---

set(POPC_CLI $<TARGET_FILE:popc-cli>)
set(TEST_DATA_DIR "${CMAKE_CURRENT_SOURCE_DIR}")

# Help / version
add_test(NAME cli_version COMMAND ${POPC_CLI} --version)
set_tests_properties(cli_version PROPERTIES
    PASS_REGULAR_EXPRESSION "POPC C\\+\\+ by Ryan N. Lichtenwalter v[0-9]+\\.[0-9]+\\.[0-9]+")

add_test(NAME cli_version_short COMMAND ${POPC_CLI} -V)
set_tests_properties(cli_version_short PROPERTIES
    PASS_REGULAR_EXPRESSION "v[0-9]+\\.[0-9]+\\.[0-9]+")

add_test(NAME cli_help COMMAND ${POPC_CLI} --help)
set_tests_properties(cli_help PROPERTIES PASS_REGULAR_EXPRESSION "Usage:")

add_test(NAME cli_help_short COMMAND ${POPC_CLI} -h)
set_tests_properties(cli_help_short PROPERTIES PASS_REGULAR_EXPRESSION "Usage:")

# File and stdin input paths
add_test(NAME cli_file_input
    COMMAND ${POPC_CLI} -c "${TEST_DATA_DIR}/clusters.list" "${TEST_DATA_DIR}/data.tsv")
set_tests_properties(cli_file_input PROPERTIES PASS_REGULAR_EXPRESSION "^[0-9]")

add_test(NAME cli_stdin_input
    COMMAND sh -c "cat '${TEST_DATA_DIR}/data.tsv' | ${POPC_CLI} -c '${TEST_DATA_DIR}/clusters.list'")
set_tests_properties(cli_stdin_input PROPERTIES PASS_REGULAR_EXPRESSION "^[0-9]")

# Custom delimiter
add_test(NAME cli_delimiter_explicit_tab
    COMMAND ${POPC_CLI} -t "\\t" -c "${TEST_DATA_DIR}/clusters.list" "${TEST_DATA_DIR}/data.tsv")
set_tests_properties(cli_delimiter_explicit_tab PROPERTIES PASS_REGULAR_EXPRESSION "^[0-9]")

# Custom multiplier and power
add_test(NAME cli_custom_multiplier
    COMMAND ${POPC_CLI} -m 500.0 -c "${TEST_DATA_DIR}/clusters.list" "${TEST_DATA_DIR}/data.tsv")
set_tests_properties(cli_custom_multiplier PROPERTIES PASS_REGULAR_EXPRESSION "^[0-9]")

add_test(NAME cli_custom_power
    COMMAND ${POPC_CLI} -p 5.0 -c "${TEST_DATA_DIR}/clusters.list" "${TEST_DATA_DIR}/data.tsv")
set_tests_properties(cli_custom_power PROPERTIES PASS_REGULAR_EXPRESSION "^[0-9]")

# Verbosity levels
foreach(level 0 1 2 3 quiet warning info debug)
    add_test(NAME cli_verbosity_${level}
        COMMAND ${POPC_CLI} -v ${level} -c "${TEST_DATA_DIR}/clusters.list" "${TEST_DATA_DIR}/data.tsv")
endforeach()

# Error paths
add_test(NAME cli_missing_file COMMAND ${POPC_CLI} nonexistent.tsv)
set_tests_properties(cli_missing_file PROPERTIES WILL_FAIL true)

add_test(NAME cli_missing_clusters_file
    COMMAND ${POPC_CLI} -c nonexistent.list "${TEST_DATA_DIR}/data.tsv")
set_tests_properties(cli_missing_clusters_file PROPERTIES WILL_FAIL true)

add_test(NAME cli_too_many_args COMMAND ${POPC_CLI} file1.tsv file2.tsv)
set_tests_properties(cli_too_many_args PROPERTIES WILL_FAIL true)

add_test(NAME cli_bad_delimiter_multichar COMMAND ${POPC_CLI} -t "ab")
set_tests_properties(cli_bad_delimiter_multichar PROPERTIES WILL_FAIL true)

add_test(NAME cli_bad_multiplier COMMAND ${POPC_CLI} -m "abc" "${TEST_DATA_DIR}/data.tsv")
set_tests_properties(cli_bad_multiplier PROPERTIES WILL_FAIL true)

add_test(NAME cli_bad_power COMMAND ${POPC_CLI} -p "xyz" "${TEST_DATA_DIR}/data.tsv")
set_tests_properties(cli_bad_power PROPERTIES WILL_FAIL true)

add_test(NAME cli_bad_verbosity COMMAND ${POPC_CLI} -v 99)
set_tests_properties(cli_bad_verbosity PROPERTIES WILL_FAIL true)

add_test(NAME cli_invalid_option COMMAND ${POPC_CLI} --not-a-flag)
set_tests_properties(cli_invalid_option PROPERTIES WILL_FAIL true)

# Reject inputs whose values aren't 0/1 (parser invariant)
add_test(NAME cli_bad_data_value
    COMMAND sh -c "printf 'a\\tb\\n2\\t0\\n' | ${POPC_CLI}")
set_tests_properties(cli_bad_data_value PROPERTIES WILL_FAIL true)

add_test(NAME cli_inconsistent_columns
    COMMAND sh -c "printf 'a\\tb\\tc\\n1\\t0\\n0\\t1\\t1\\n' | ${POPC_CLI}")
set_tests_properties(cli_inconsistent_columns PROPERTIES WILL_FAIL true)

# A single instance must still be clustered: the k-modes seed is asked for
# max(1, n / 2) clusters, never zero.
add_test(NAME cli_single_instance
    COMMAND sh -c "out=$(printf 'a\\tb\\n1\\t0\\n' | ${POPC_CLI} -v quiet) && test \"$out\" = 0")

# A truncated final row is a parse error, not a phantom instance.
add_test(NAME cli_truncated_final_row
    COMMAND sh -c "printf 'a\\tb\\n1\\t0\\n1\\t' | ${POPC_CLI} -v quiet 2>&1; echo \"exit=$?\"")
set_tests_properties(cli_truncated_final_row PROPERTIES
    PASS_REGULAR_EXPRESSION "parse error: truncated final row at line 3.*exit=2")

# Cluster labels must be non-negative decimal integers that fit in size_t.
# Each case runs against the two-instance input below and must exit 2 with a
# diagnostic naming the bad label, rather than crash (operator>> used to wrap
# -1 to SIZE_MAX and size the compaction table at 0).
set(POPC_TWO_ROWS "printf 'a\\tb\\n1\\t0\\n0\\t1\\n'")
# The bad label is the last entry, where main's operator>> loop used to accept
# a numeric prefix (1x, 1.0, 0x1) or a sign (+1, -0) silently.
foreach(case IN ITEMS negative:-1 minus_zero:-0 plus_signed:+1 huge:18446744073709551616
                      not_a_number:x trailing_garbage:1x decimal:1.0 hex:0x1)
    string(REPLACE ":" ";" parts "${case}")
    list(GET parts 0 name)
    list(GET parts 1 label)
    set(cfile "${CMAKE_CURRENT_BINARY_DIR}/clusters_${name}.list")
    string(REPLACE "+" "[+]" label_regex "${label}")
    add_test(NAME cli_clusters_label_${name}
        COMMAND sh -c "printf '0\\n%s\\n' '${label}' > '${cfile}' && ${POPC_TWO_ROWS} | ${POPC_CLI} -c '${cfile}' 2>&1; echo \"exit=$?\"")
    set_tests_properties(cli_clusters_label_${name} PROPERTIES
        PASS_REGULAR_EXPRESSION "invalid cluster label '${label_regex}'.*exit=2")
endforeach()

# Sparse labels are supported: any non-negative labels are compacted in
# order of first appearance, so each sparse file below must produce exactly
# the output of its dense equivalent. Labels at or above the instance count
# (including 1-based numbering) and very large labels are part of that.
foreach(case IN ITEMS sparse:5,7:0,1 one_based:1,2:0,1 large_same:1000000,1000000:0,0
                      max_size_t:18446744073709551615,0:0,1)
    string(REPLACE ":" ";" parts "${case}")
    list(GET parts 0 name)
    list(GET parts 1 sparse)
    list(GET parts 2 dense)
    string(REPLACE "," "\\n" sparse_lines "${sparse}")
    string(REPLACE "," "\\n" dense_lines "${dense}")
    set(sfile "${CMAKE_CURRENT_BINARY_DIR}/clusters_${name}_sparse.list")
    set(dfile "${CMAKE_CURRENT_BINARY_DIR}/clusters_${name}_dense.list")
    add_test(NAME cli_clusters_label_${name}
        COMMAND sh -c "printf '${sparse_lines}\\n' > '${sfile}' && printf '${dense_lines}\\n' > '${dfile}' && s=$(${POPC_TWO_ROWS} | ${POPC_CLI} -v quiet -c '${sfile}') && d=$(${POPC_TWO_ROWS} | ${POPC_CLI} -v quiet -c '${dfile}') && test -n \"$s\" && test \"$s\" = \"$d\"")
endforeach()

# Sparse labels on the 14-row regression input: shifting every label of
# clusters.list by 1000 must not change the output.
add_test(NAME regression_data_tsv_shifted_labels
    COMMAND sh -c "awk '{ print $1 + 1000 }' '${TEST_DATA_DIR}/clusters.list' > '${CMAKE_CURRENT_BINARY_DIR}/clusters_shifted.list' && ${POPC_CLI} -v quiet -c '${CMAKE_CURRENT_BINARY_DIR}/clusters_shifted.list' '${TEST_DATA_DIR}/data.tsv' | diff - '${TEST_DATA_DIR}/expected_output.list'")

# A header with zero data rows is a valid, empty dataset: exit 0, no output.
add_test(NAME cli_header_only
    COMMAND sh -c "out=$(printf 'a\\tb\\n' | ${POPC_CLI} -v quiet) && test -z \"$out\"")

# A final row without its newline is reported as end of input, not as an
# invalid 0xFF character.
add_test(NAME cli_missing_final_newline
    COMMAND sh -c "printf 'a\\tb\\n1\\t0' | ${POPC_CLI} -v quiet 2>&1; echo \"exit=$?\"")
set_tests_properties(cli_missing_final_newline PROPERTIES
    PASS_REGULAR_EXPRESSION "unexpected end of input at line 2.*exit=2")

# Empty input (no header, no rows) must not crash; exit cleanly with no output.
add_test(NAME cli_empty_input
    COMMAND sh -c "printf '' | ${POPC_CLI} -v quiet")

# --- Regression: deterministic output for known input ---
#
# Uses --clusters to bypass the random-seeded k-modes seeder, so the popc
# refinement runs against a fixed initial partition. The expected output is
# captured from a run of the verified-correct implementation; any future
# refactor that changes the algorithm's behavior on this input will fail
# this test.

add_test(NAME regression_data_tsv
    COMMAND sh -c "${POPC_CLI} -v quiet -c '${TEST_DATA_DIR}/clusters.list' '${TEST_DATA_DIR}/data.tsv' | diff - '${TEST_DATA_DIR}/expected_output.list'")
