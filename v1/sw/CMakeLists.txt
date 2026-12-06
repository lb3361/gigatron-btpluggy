cmake_minimum_required(VERSION 3.16)
include($ENV{IDF_PATH}/tools/cmake/project.cmake)
idf_build_set_property(MINIMAL_BUILD ON)

# - br/edr: force MASTER as the accept-time role hint (see l2c_link_hci_conn_req).
idf_build_set_property(COMPILE_OPTIONS "-DL2CAP_DESIRED_LINK_ROLE=HCI_ROLE_MASTER" APPEND)

project(btpluggy)

