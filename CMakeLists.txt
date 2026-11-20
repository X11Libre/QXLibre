cmake_minimum_required(VERSION 3.22)
include(.cmake.conf)
project(QXLibre VERSION "${QT_REPO_MODULE_VERSION}" LANGUAGES CXX C)
# Any patch release of the branch's Qt minor: distributions ship different ones.
set(QXLIBRE_QT_VERSION "${PROJECT_VERSION_MAJOR}.${PROJECT_VERSION_MINOR}")
find_package(Qt6 ${QXLIBRE_QT_VERSION} CONFIG REQUIRED COMPONENTS BuildInternals)
qt_internal_project_setup()
find_package(Qt6 ${QXLIBRE_QT_VERSION} CONFIG REQUIRED COMPONENTS Core Gui)
qt_build_repo()
