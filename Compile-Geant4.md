git clone https://github.com/Geant4/geant4.git

cd geant4



go to the source folder not the build,

`vi geant/cmake/Modules/Geant4MakeRules_Cxx.make`

add replace the line

` set(CMAKE_CXX_FLAGS_RELEASE_INIT "-O3 -DNDEBUG")`

With

` set(CMAKE_CXX_FLAGS_RELEASE_INIT "-O3 -g -march=native")`

Additionally the flag DG4USE_STD17 looks like is ignored or overriden somewhere, 

 `vi geant4/config/sys/Linux-g++.gmk `

and replace all 11 or 14 to 17 and gg all




mkdir build

cd build

cmake -DCMAKE_INSTALL_PREFIX=DOVE_VORRAI SIA INSTALLATO -DGEANT4_USE_QT=ON -DGEANT4_USE_OPENGL_X11=ON -DGEANT4_USE_RAYTRACER_X11=ON -DGEANT4_USE_GDML=ON -DGEANT4_USE_SYSTEM_CLHEP=OFF -DGEANT4_BUILD_TLS_MODEL=initial-exec -DGEANT4_BUILD_MULTITHREADED=ON -DGEANT4_INSTALL_DATA=ON ../



important before compiling again, clean the cache
 rm CMake* -R
 rm MakeFile 

after that, "make -j 16 VERBOSE=1 " 
il verbose lo mettiamo che non ci spaventa vedere cosa avviene per davvero ...
 and "make install" to install 

