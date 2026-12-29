cmake_minimum_required(VERSION 3.16)

include(GNUInstallDirs)

set( HEADER_FILES inc/object_mutex.hpp )

add_library(object_mutex INTERFACE)
# target_sources(
#     object_mutex
#     INTERFACE
#         FILE_SET HEADERS
#         BASE_DIRS ${CMAKE_CURRENT_SOURCE_DIR}/inc
#         FILES
#             ${HEADER_FILES}
# )
set_target_properties(object_mutex PROPERTIES PUBLIC_HEADER "${HEADER_FILES}")
target_include_directories(object_mutex INTERFACE
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/inc>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)

include(CMakePackageConfigHelpers)

install(TARGETS object_mutex
        EXPORT object_mutexTargets
        PUBLIC_HEADER
          DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/
)

set(object_mutex_INSTALL_CMAKEDIR
    ${CMAKE_INSTALL_LIBDIR}/cmake/object_mutex
)

configure_package_config_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/object_mutexConfig.cmake.in
    ${CMAKE_CURRENT_BINARY_DIR}/object_mutexConfig.cmake
    INSTALL_DESTINATION ${object_mutex_INSTALL_CMAKEDIR}
)
write_basic_package_version_file(
    ${CMAKE_CURRENT_BINARY_DIR}/object_mutexConfigVersion.cmake
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion
)

install(
    EXPORT object_mutexTargets
    FILE object_mutexTargets.cmake
    NAMESPACE object_mutex::
    DESTINATION ${object_mutex_INSTALL_CMAKEDIR}
)
install(
    FILES
        ${CMAKE_CURRENT_BINARY_DIR}/object_mutexConfig.cmake
        ${CMAKE_CURRENT_BINARY_DIR}/object_mutexConfigVersion.cmake
    DESTINATION ${object_mutex_INSTALL_CMAKEDIR}
)
