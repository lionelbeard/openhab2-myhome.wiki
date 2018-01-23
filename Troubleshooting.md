**Problem**
Openhab refuses to start with error in syslog:
> karaf[13549]: There is a Root instance already running with name openhab and pid 602

**Solution**
edit /srv/openhab2-userdata/tmp/instances/instance.properties and set pid to 0