# Partie Apache 


## Module Apache mod_jk

### Configurer clustering worker

$APACHE_HOME/conf/worker.properties

`#`
`# workers.properties`
`#`
`# list the workers by name`
`worker.list=DLOG4J, status`
`# localhost server 1`
`# ------------------------`
`worker.s1.port=8109`
`worker.s1.host=localhost`
`worker.s1.type=ajp13`
`# localhost server 2`
`# ------------------------`
`worker.s2.port=8209`
`worker.s2.host=localhost`
`worker.s2.type=ajp13`
`worker.s2.stopped=1`
`worker.DLOG4J.type=lb`
`worker.retries=3`
`worker.DLOG4J.balanced_workers=s1, s2`
`worker.DLOG4J.sticky_session=1`
`worker.status.type=status`




### Installer mod_jk



### Configuration mod_jk




# Partie Tomcat


