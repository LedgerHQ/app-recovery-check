# The minimum CMake version is set by the SDK presets (CMakePresets.json)
cmake_minimum_required(VERSION ${LEDGER_CMAKE_MINIMUM_VERSION})

# Application version
project(app-recovery-check VERSION 1.6.1 LANGUAGES C)

# Emulator tests only: fixed keyboard layout and clear screens
option(KEYBOARD_NOT_SHUFFLED "Display the keyboard keys in a fixed order (tests only)" OFF)
option(SCREEN_NOT_OBFUSCATED "Display the screens without obfuscation (tests only)" OFF)

# The SDK keyboard reads KEYBOARD_NOT_SHUFFLED too: define it before the SDK is added
if(KEYBOARD_NOT_SHUFFLED)
    message(STATUS "KEYBOARD_NOT_SHUFFLED ENABLED")
    add_compile_definitions(KEYBOARD_NOT_SHUFFLED)
endif()

include($ENV{BOLOS_SDK}/cmake/LedgerApp.cmake)

ledger_app(
    # Application name
    NAME        "Recovery Check"

    # Settings "Developer" line, and copyright holder ("(c) <year>" is prepended)
    AUTHOR      "Ledger"
    COPYRIGHT   "Ledger SAS"

    # Application variants
    VARIANT_PARAM NONE
    VARIANTS      recovery_check

    # Application icons
    ICON_NANOX  icons/nanox_recovery_check.gif
    ICON_NANOS2 icons/nanox_recovery_check.gif
    ICON_STAX   icons/stax_recovery_check.gif
    ICON_FLEX   icons/flex_recovery_check.gif
    ICON_APEX_P icons/apex_recovery_check.png

    # Home Screen icon of the Nano devices, generated from the App icon
    ICON_HOME_NANO glyphs/home_recovery_check_14px.gif

    # Application glyphs
    GLYPHS_DIR  glyphs

    # Application allowed derivation curves, no derivation path
    CURVES      secp256k1

    PERMISSIONS
        DERIVE_MASTER

    FEATURES
        NBGL_KEYBOARD

    DISABLE
        STACK_PROTECTOR
        LINK_TIME_OPTIMIZATION
)

if(SCREEN_NOT_OBFUSCATED)
    message(STATUS "SCREEN_NOT_OBFUSCATED ENABLED")
    target_compile_definitions(app PRIVATE SCREEN_NOT_OBFUSCATED)
endif()

########################################
#              Unit tests              #
########################################
if(BUILD_UNIT_TESTS)
    add_subdirectory(tests/unit)
endif()
