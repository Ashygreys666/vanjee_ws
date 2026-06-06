cmake_minimum_required(VERSION 3.5)

project(vanjee_driver_demos)

message(=============================================================)
message("-- Ready to compile demos")
message(=============================================================)

option(DISABLE_PCAP_PARSE                             "Disable PCAP file parse"                                           ON )
option(ENABLE_PCL_POINTCLOUD                          "Enable PCL Point Cloud"                                            OFF)
option(ENABLE_TRANSFORM                               "Enable transform functions"                                        OFF)
option(ENABLE_GTEST                                   "Enable gtest value"                                                OFF)
option(ENABLE_EPOLL_RECEIVE                           "Receive packets with epoll() instead of select()"                  OFF)
option(ENABLE_WAIT_IF_QUEUE_EMPTY                     "Enable waiting for a while in handle thread if the queue is empty" OFF)
option(ENABLE_TIMESTAMP_TRANS_WITH_LOCAL_TIME_ZONE    "Enable transform timestamp to datetime with local time zone"       OFF)
option(ENABLE_GRAVITY_ACCELERATION_REMOVE             "Enable Gravity acceleration remove"                                OFF)
option(FILTER_DLL_ENABLE                              "Enablement is required when using the WLR-760"                     OFF)


if(${DISABLE_PCAP_PARSE})
  add_definitions("-DDISABLE_PCAP_PARSE")
else()
  if(WIN32)
    set(CMAKE_MODULE_PATH ${CMAKE_CURRENT_LIST_DIR}/cmake)
    find_package(PCAP REQUIRED)
    include_directories(${PCAP_INCLUDE_DIR})
    list(APPEND EXTERNAL_LIBS ${PCAP_LIBRARY})
  else()
    list(APPEND EXTERNAL_LIBS pcap)
  endif()
endif()

if (${ENABLE_PCL_POINTCLOUD})

  find_package(PCL REQUIRED)
  include_directories(${PCL_INCLUDE_DIRS})
  link_directories(${PCL_LIBRARY_DIRS})
  add_definitions(${PCL_DEFINITIONS})

endif (${ENABLE_PCL_POINTCLOUD})

if(${ENABLE_TRANSFORM})
 add_definitions("-DENABLE_TRANSFORM")

 find_package(Eigen3 REQUIRED)
 include_directories(${EIGEN3_INCLUDE_DIR})
endif()

if(${ENABLE_GTEST})
 add_definitions("-DENABLE_GTEST")
endif()

if(${ENABLE_EPOLL_RECEIVE})
  add_definitions("-DENABLE_EPOLL_RECEIVE")
endif()

if(${ENABLE_WAIT_IF_QUEUE_EMPTY})
  add_definitions("-DENABLE_WAIT_IF_QUEUE_EMPTY")
endif()

if(${ENABLE_TIMESTAMP_TRANS_WITH_LOCAL_TIME_ZONE})
  add_definitions("-DENABLE_TIMESTAMP_TRANS_WITH_LOCAL_TIME_ZONE")
endif()

if(${ENABLE_GRAVITY_ACCELERATION_REMOVE})
  add_definitions("-DENABLE_GRAVITY_ACCELERATION_REMOVE")
endif()

find_package(vanjee_driver REQUIRED)
include_directories(${VANJEE_DRIVER_INCLUDE_DIRS})

if(${FILTER_DLL_ENABLE})

  get_filename_component(LIB_DIR "${CMAKE_CURRENT_LIST_DIR}/.." ABSOLUTE)
  message(STATUS "CMAKE_SYSTEM_PROCESSOR: ${CMAKE_SYSTEM_PROCESSOR}")

  if(CMAKE_SYSTEM_PROCESSOR MATCHES "x86|i386|i686|AMD64")
      message(STATUS "Target architecture: x86")
      find_library(VANJEE_FILTER_LIB
          NAMES VanJeeLaser760Filter_linux_x86
          PATHS ${LIB_DIR}
      )
  elseif(CMAKE_SYSTEM_PROCESSOR MATCHES "arm|aarch64")
      message(STATUS "Target architecture: ARM")
      find_library(VANJEE_FILTER_LIB
          NAMES VanJeeLaser760Filter_linux_aarch64
          PATHS ${PROJECT_SOURCE_DIR}/src/vanjee_driver
      )
  endif()
  message(STATUS "Found dynamic library")
  add_definitions(-DFILTER_DLL_ENABLE)

endif()

add_executable(demo_online
              demo_online.cpp)
target_link_libraries(demo_online
                    ${EXTERNAL_LIBS} ${VANJEE_DRIVER_LIBRARIES})

if((VANJEE_FILTER_LIB))
  target_link_libraries(demo_online ${VANJEE_FILTER_LIB})
endif()

add_executable(demo_online_multi_lidars
              demo_online_multi_lidars.cpp)

target_link_libraries(demo_online_multi_lidars
                    ${EXTERNAL_LIBS} ${VANJEE_DRIVER_LIBRARIES})

if((VANJEE_FILTER_LIB))
  target_link_libraries(demo_online_multi_lidars ${VANJEE_FILTER_LIB})
endif()

if(NOT ${DISABLE_PCAP_PARSE})

add_executable(demo_pcap
               demo_pcap.cpp)

target_link_libraries(demo_pcap
                     ${EXTERNAL_LIBS} ${VANJEE_DRIVER_LIBRARIES})

if((VANJEE_FILTER_LIB))
  target_link_libraries(demo_pcap ${VANJEE_FILTER_LIB})
endif()

else()

add_definitions("-DDISABLE_PCAP_PARSE")
                     
endif()
