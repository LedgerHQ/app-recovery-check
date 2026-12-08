# Included from the app root CMakeLists.txt, which owns the SDK subdirectory,
# LedgerUT and the `app` coverage library.

# libsodium computes the real SHA-512, HMAC and PBKDF2 behind the crypto mocks
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")
find_package(Sodium REQUIRED)

#######################################################################
#             Setup app specific includes & compile defs              #
#######################################################################
set(SRC_DIR ${PROJECT_SOURCE_DIR}/src)
set(FAKES_DIR ${CMAKE_CURRENT_SOURCE_DIR}/fakes)

set(UT_INCLUDE_DIRS
    ${FAKES_DIR}
    ${LEDGER_APP_INCLUDE_DIRS}
    ${UT_INCLUDE_DIRS_SDK}
)

# Mnemonic code with the real crypto, computed by fake_crypto.c behind the mocks
set(MNEMONIC_SOURCES
    ${SRC_DIR}/nbgl/mnemonic.c
    ${SRC_DIR}/mnemonic_common/seed_bip39.c
    ${SRC_DIR}/mnemonic_common/seed_rom_variables.c
    ${FAKES_DIR}/fake_crypto.c
    ${FAKES_DIR}/fake_sdk.c
)

set(CRYPTO_MOCK_HEADERS
    ${LEDGER_SDK_ROOT}/lib_cxng/include/lcx_hmac.h
    ${LEDGER_SDK_ROOT}/lib_cxng/include/lcx_pbkdf2.h
    ${LEDGER_SDK_ROOT}/lib_cxng/include/lcx_sha256.h
    ${LEDGER_SDK_ROOT}/include/os_seed.h
    ${LEDGER_SDK_ROOT}/include/os_utils.h
)

set(UT_COMPILE_DEFS
    ${UT_COMPILE_DEFS_SDK}
)

#######################################################################
#                        LedgerUT test suites                         #
#######################################################################
ledger_unit_tests_add_test(
    NAME         test_nbgl_mnemonic
    SOURCES      ${MNEMONIC_SOURCES}
    MOCK_HEADERS ${CRYPTO_MOCK_HEADERS}
    INCLUDE_DIRS ${UT_INCLUDE_DIRS}
    COMPILE_DEFS ${UT_COMPILE_DEFS}
)
target_link_libraries(test_nbgl_mnemonic PRIVATE sodium)

ledger_unit_tests_add_test(
    NAME         test_bip39
    SOURCES      ${MNEMONIC_SOURCES}
    MOCK_HEADERS ${CRYPTO_MOCK_HEADERS}
    INCLUDE_DIRS ${UT_INCLUDE_DIRS}
    COMPILE_DEFS ${UT_COMPILE_DEFS}
)
target_link_libraries(test_bip39 PRIVATE sodium)

ledger_unit_tests_add_test(
    NAME         test_ui
    SOURCES      ${SRC_DIR}/nbgl/ui.c
                 ${MNEMONIC_SOURCES}
                 ${FAKES_DIR}/fake_glyphs.c
    MOCK_HEADERS ${CRYPTO_MOCK_HEADERS}
                 ${LEDGER_SDK_ROOT}/lib_nbgl/include/nbgl_use_case.h
                 ${LEDGER_SDK_ROOT}/lib_standard_app/main_std_app.h
    INCLUDE_DIRS ${UT_INCLUDE_DIRS}
    COMPILE_DEFS ${UT_COMPILE_DEFS}
)
target_link_libraries(test_ui PRIVATE sodium)
