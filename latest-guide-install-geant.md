1) download 
2) have in geant folder, 3 folders: geant4, geant4....qst with the include and the data
3) the build 


4) install gcc, qt creator, zypper in gcc-7 gcc7-c++ make git libexpat-devel cmake libxerces-c-devel, 
5) do what is written in https://github.com/nancybellingan/internship_si_2018/wiki/Change-compiler

6) into geant4/cmake/Modules/Geant4MakeRules_cxx.cmake
 replace the line
set(CMAKE_CXX_FLAGS_RELEASE_INIT "-O3 -DNDEBUG")
With
set(CMAKE_CXX_FLAGS_RELEASE_INIT "-O3 -g -DNDEBUG -march=native")

6) with sudo rights, the export part to do inside of build https://github.com/nancybellingan/internship_si_2018/wiki/Run-Project

7) in build: cmake -DCMAKE_PREFIX_PATH=/home/nancy/geant/geant4.10.04.1qst/ -DGEANT4_USE_QT=OFF -DGEANT4_USE_OPENGL_X11=OFF -DGEANT4_USE_RAYTRACER_X11=OFF -DGEANT4_USE_GDML=OFF -DGEANT4_USE_SYSTEM_CLHEP=OFF -DGEANT4_BUILD_TLS_MODEL=initial-exec -DGEANT4_BUILD_MULTITHREADED=ON -DGEANT4_INSTALL_DATA=ON -DGEANT4_BUILD_CXXSTD=17 ../geant4/

8) after that, "make -j 16 VERBOSE=1 " il verbose lo mettiamo che non ci spaventa vedere cosa avviene per davvero ... and "make install" to install