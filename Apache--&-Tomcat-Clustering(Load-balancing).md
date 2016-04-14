# Partie Apache 


## Module Apache mod_jk

### Configurer clustering worker

***

$APACHE_HOME/conf/worker.properties

Version simple : 
```
ps=/
worker.list=default
worker.default.port=8009
worker.default.host=127.0.0.1
worker.default.type=ajp13

```

Version complexe : 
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

Prendre le binaire mod_jk en fonction de la version Apache, décompresser le fichier dans un répertoire et copier le fichier mod_jk.so dans le répertoire "modules" présent dans l’arborescence d'Apache.


### Configuration mod_jk

***

```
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
```

Configurer les redirections url /sample vers les serveurs Tomcat

Version simple : 
```
JkMount /sample default
JkMount /sample/* default
```

Version complexe : 
```
JkMount /sample CServer
JkMount /sample/* CServer

```


```
# Configure monitoring JKSTATS pour JK

JkMount /jkmanager/* jkstatus

<Location /jkmanager>

Order deny, allow

Deny from all

Allow from localhost

</Location>

```

L'accéder au servlet tomcat  : 

http://mon_server_tomcat:port/sample 

et aussi:
http://mon_serveur_apache:port/sample
 

# Partie Tomcat

## Enabling session replication


* Serializable Session Attributes

* Sticky Sessions

## Make Your Applications Distributable

* Inculde distributable dans le fichier WEB-INF/web.xml

<distributable />

<Context distributable="true">

Session attributes must implement java.io.Serializable.

HttpSession.setAttribute() must be called any time changes are made to an object that belongs to a session, so that the session replicator can distribute the changes across the cluster

The sessions must not be so big that they overload the server with traffic when copied.

## Setting jvmRoute

The jvmRoute attribute of the Engine element allows the load balancer to match requests to the JVM currently responsible for updating the relevant session. It does this by appending the name of the JVM to the JSESSIONID of the request, and matching this against the worker name provided in workers.properites.


## Keeping your Workers in Sync


NTP  


