if problems when compiling,
go to the source folder not the build, example geant/geant4/cmake/Modules/ and open Geant4MakeRules_Cxx.make:

add set(CMAKE_CXX_FLAGS_RELEASE_INIT "-03 -g -march=native")