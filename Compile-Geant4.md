git clone https://github.com/Geant4/geant4.git

cmake -DCMAKE_INSTALL_PREFIX=/home/nancy/geant/geant4-10.4.1qst/ -DGEANT4_USE_QT=ON -DGEANT4_USE_OPENGL_X11=ON -DGEANT4_USE_RAYTRACER_X11=ON -DGEANT4_USE_GDML=ON -DGEANT4_USE_SYSTEM_CLHEP=OFF -DGEANT4_BUILD_TLS_MODEL=initial-exec -DGEANT4_BUILD_MULTITHREADED=ON /home/nancy/geant/geant4-10.4.1qst/

after that, "make install" to install 

if problems when compiling, go to the source folder not the build, example geant/geant4/cmake/Modules/ and open Geant4MakeRules_Cxx.make:
add set(CMAKE_CXX_FLAGS_RELEASE_INIT "-03 -g -march=native")

if you know what you are doing change from c++11 to c++17
config/sys/ file linux-g++.gmk 
G4USE_STD17 to use g++17 and just to be sure change all 11 or 14 to 17 forced since it's a mess


important before compiling again, clean the cache
rm CMake* -R
rm MakeFile 