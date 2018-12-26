git clone https://github.com/Geant4/geant4.git

cd geant4



go to the source folder not the build,

`vi cmake/Modules/Geant4MakeRules_cxx.cmake`

add replace the line

` set(CMAKE_CXX_FLAGS_RELEASE_INIT "-O3 -DNDEBUG")`

With

` set(CMAKE_CXX_FLAGS_RELEASE_INIT "-O3 -g -march=native")`

YES I know I should find a way to force CMAKE_CXX_FLAGS_RELWITHDEBINFO_INIT, or even add another line, but the whole CMAKE bandwagon is braindead, so I just specify what I want when I need.

mkdir build

cd build

cmake -DCMAKE_INSTALL_PREFIX_PATH=(cartella con include, sqt in my case) -DGEANT4_USE_QT=OFF -DGEANT4_USE_OPENGL_X11=OFF -DGEANT4_USE_RAYTRACER_X11=OFF -DGEANT4_USE_GDML=OFF -DGEANT4_USE_SYSTEM_CLHEP=OFF -DGEANT4_BUILD_TLS_MODEL=initial-exec -DGEANT4_BUILD_MULTITHREADED=ON -DGEANT4_INSTALL_DATA=ON -DGEANT4_BUILD_CXXSTD=17 ../(cartella con cmakefile, geant4 per me)



important before compiling again, clean the cache
 rm CMake* -R
 rm MakeFile 

after that, "make -j 16 VERBOSE=1 " 
il verbose lo mettiamo che non ci spaventa vedere cosa avviene per davvero ...
 and "make install" to install 

Export the enviroment variable of the Dataset ? but how... is simpler to change the C++ to self inject this!


cmake -DCMAKE_INSTALL_PREFIX_PATH=/home/nancy/geant10.4.2/geant4.10.04.p02-install -DGEANT4_USE_QT=OFF -DGEANT4_USE_OPENGL_X11=OFF -DGEANT4_USE_RAYTRACER_X11=OFF -DGEANT4_USE_GDML=OFF 
-DGEANT4_USE_SYSTEM_CLHEP=OFF -DGEANT4_BUILD_TLS_MODEL=initial-exec -DGEANT4_BUILD_MULTITHREADED=ON -DGEANT4_INSTALL_DATA=ON 
-DCMAKE_BUILD_TYPE=RelWithDebInfo -DGEANT4_BUILD_CXXSTD=17 ../geant4.10.04.p02