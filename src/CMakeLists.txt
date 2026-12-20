find_package(Boost REQUIRED COMPONENTS filesystem OPTIONAL_COMPONENTS system)

rock_library(qxcfg
    SOURCES Configuration.cpp
        utils/XMLUtils.cpp
    HEADERS Configuration.hpp
        utils/XMLUtils.hpp
    DEPS_PKGCONFIG
        libxml-2.0
        base-logging
    DEPS
        ${Boost_LIBRARIES}
)
