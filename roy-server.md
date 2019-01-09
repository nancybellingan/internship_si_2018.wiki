prima se non ci sta cat .ssh/id_rsa.pub



ssh nancy@s10.chameleon.ad (per accedere il server da remoto)
scollegarmi: control a, d
scollegarsi dal server: control d

scp -Cr -P 2702 "ryzen2@127.0.0.1:/home/ryzen2/SiDetPhant-build/albedopos0/1544958293albedopos0withwalls_300kk" .
rsync -r -a -v -e ssh ryzen2@localhost:~/SiDetPhant-build/fast\ pos\ 1 ~/tunnel

screen -dRR simulazione per fare la sim


source enviroVar (after compile, in build)


copy data:
rsync -rPz /my/local/dir/ workstation:/my/remote/dir


to login into r3:
1) login into s10
2) ssh ryzen3@localhost -p 2703

to login into r2:
2)ssh ryzen2@localhost -p 2702