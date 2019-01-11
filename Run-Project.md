I have no idea how to set env variable without wrapping the program, so just copy past before exect something like in a file and than before the execution call source "FILENAME"

`export G4NEUTRONHPDATA="/home/ryzen3/geant4-10.4/share/Geant4-10.4.2/data/G4NDL4.5"`


`export G4LEDATA="/home/ryzen3/geant4-10.4/share/Geant4-10.4.2/data/G4EMLOW7.3"`


`export G4LEVELGAMMADATA="/home/ryzen3/geant4-10.4/share/Geant4-10.4.2/data/PhotonEvaporation5.2"`


`export G4RADIOACTIVEDATA="/home/ryzen3/geant4-10.4/share/Geant4-10.4.2/data/RadioactiveDecay5.2"`


`export G4NEUTRONXSDATA="/home/ryzen3/geant4-10.4/share/Geant4-10.4.2/data/G4NEUTRONXS1.4"`


`export G4PIIDATA="/home/ryzen3/geant4-10.4/share/Geant4-10.4.2/data/G4PII1.3"`


`export G4REALSURFACEDATA="/home/ryzen3/geant4-10.4/share/Geant4-10.4.2/data/RealSurface2.1.1"`


`export G4SAIDXSDATA="/home/ryzen3/geant4-10.4/share/Geant4-10.4.2/data/G4SAIDDATA1.1"`


`export G4ABLADATA="/home/ryzen3/geant4-10.4/share/Geant4-10.4.2/data/G4ABLA3.1"`


`export G4ENSDFSTATEDATA="/home/ryzen3/geant4-10.4/share/Geant4-10.4.2/data/G4ENSDFSTATE2.2"`

------------------------------
r2 

`export G4NEUTRONHPDATA="/home/ryzen2/geant4-10.4/share/Geant4-10.5.0/data/G4NDL4.5"`


`export G4LEDATA="/home/ryzen2/geant4-10.4/share/Geant4-10.5.0/data/G4EMLOW7.4"`


`export G4LEVELGAMMADATA="/home/ryzen2/geant4-10.4/share/Geant4-10.5.0/data/PhotonEvaporation5.2"`


`export G4RADIOACTIVEDATA="/home/ryzen2/geant4-10.4/share/Geant4-10.5.0/data/RadioactiveDecay5.2"`


`export G4NEUTRONXSDATA="/home/ryzen2/geant4-10.4/share/Geant4-10.5.0/data/G4NEUTRONXS2.0"`


`export G4PIIDATA="/home/ryzen2/geant4-10.4/share/Geant4-10.5.0/data/G4PII1.3"`


`export G4REALSURFACEDATA="/home/ryzen2/geant4-10.4/share/Geant4-10.5.0/data/RealSurface2.1.1"`


`export G4SAIDXSDATA="/home/ryzen2/geant4-10.4/share/Geant4-10.5.0/data/G4SAIDDATA1.1"`


`export G4ABLADATA="/home/ryzen2/geant4-10.4/share/Geant4-10.5.0/data/G4ABLA3.1"`


`export G4ENSDFSTATEDATA="/home/ryzen2/geant4-10.4/share/Geant4-10.5.0/data/G4ENSDFSTATE2.2"`

-------------------------------------

ryzen3@linux-bjjv: ´~/SiDetPhant/build>cmake -DCMAKE_PREFIX_PATH=~/geant4.10.4 ../´
´make -j 16´

----------
s10
`export G4ABLADATA="/home/nancy/geant4/build/data/G4ABLA3.1"`

`export G4LEDATA="/home/nancy/geant4/build/data/G4EMLOW7.7"`

`export G4ENSDFSTATEDATA="/home/nancy/geant4/build/data/G4ENSDFSTATE2.2"`

`export G4NEUTRONHPDATA="/home/nancy/geant4/build/data/G4NDL4.5"`

`export G4PIIDATA="/home/nancy/geant4/build/data/G4PII1.3"`

`export G4SAIDXSDATA="/home/nancy/geant4/build/data/G4SAIDDATA1.1"`

`export G4LEVELGAMMADATA="/home/nancy/geant4/build/data/PhotonEvaporation5.3"`

`export G4RADIOACTIVEDATA="/home/nancy/geant4/build/data/RadioactiveDecay5.3"`

`export G4REALSURFACEDATA="/home/nancy/geant4/build/data/RealSurface2.1.1"`



SERVER


`export G4NEUTRONHPDATA="~/geant4/build/data/G4NDL4.5"`


`export G4LEDATA="~/geant4/build/data/G4EMLOW7.7"`


`export G4LEVELGAMMADATA="~/geant4/build/data/PhotonEvaporation5.3"`


`export G4RADIOACTIVEDATA="~/geant4/build/data/RadioactiveDecay5.3"`


`export G4NEUTRONXSDATA="~/geant4/build/data/G4PARTICLEXS1.1"`


`export G4PIIDATA="~/geant4/build/data/G4PII1.3"`


`export G4REALSURFACEDATA="~/geant4/build/data/RealSurface2.1.1"`


`export G4SAIDXSDATA="~/geant4/build/data//G4SAIDDATA2.0"`


`export G4ABLADATA="~/geant4/build/data/G4ABLA3.1"`


`export G4ENSDFSTATEDATA="~/geant4/build/data/G4ENSDFSTATE2.2"`


