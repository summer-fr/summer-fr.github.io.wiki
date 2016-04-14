# Partie Apache 


## Module Apache mod_jk

### Configurer clustering worker

***

$APACHE_HOME/conf/worker.properties

```
#
# workers.properties
#
# list the workers by name
worker.list=CServer, status
# localhost server 1
# ------------------------
worker.s1.port=8109
worker.s1.host=localhost
worker.s1.type=ajp13
# localhost server 2
# ------------------------
worker.s2.port=8209
worker.s2.host=localhost
worker.s2.type=ajp13
worker.s2.stopped=1
worker.CServer.type=lb
worker.retries=3
worker.CServer.balanced_workers=s1, s2
worker.CServer.sticky_session=1
worker.status.type=status

```

Worker de type 'ajp13' : s1(Port 8109) et s2(Port 8209). 

worker.CServer.type=lb : worker de type load balance, son nom est CServer

worker.status.type=status :  worker défini pour le module JK

woker disponible :  CServer, status





### Installer mod_jk

***




### Configuration mod_jk

***

'''
# (httpd.conf)
# charger le module mod_jk
LoadModule jk_module modules/mod_jk.so

#
# Configure mod_jk
#
JkWorkersFile conf/workers.properties
JkMountFile conf/uriworkermap.properties
JkLogFile logs/mod_jk.log
JkLogLevel warn

'''



# Partie Tomcat

