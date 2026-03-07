### How to setup the official MongoDB docker container
1. import unifi-mongodb docker template
1. `docker exec -it unifi-mongodb /bin/bash`
1. `mongosh`
1. `use admin`
1. `db.createUser({user: "unifi", pwd: "<redactedpassword>", roles: [{ db: "unifidb", role: "dbOwner" }, { db: "unifidb_stat", role: "dbOwner" }, { db: "unifidb_audit", role: "dbOwner" }]})`

#### Useful commands
- `show dbs` //list databases 
- `use <dbname>` //switch db
- `show users` //list users on the selected database
- `db.dropUser("username_to_delete")` //delete user

### How to setup the new unifi-network-application Docker container
1. import unifi-network-application docker template
- free up port 1900 from plex if necessary (I just changed the plex dlna port from 1900 to 1919)
- make sure the password is url encoded!!! 
- Note* These mongo db env values are evaluated on the first run only, so if something gets screwed up just blow the container and config directory away and rebuild from scratch. 

## References
- https://docs.linuxserver.io/images/docker-unifi-network-application/

## Archive
### How to setup the old Unifi Docker
* import docker template
* run setup wizard
* refer to Ubiquiti page for app/network setup https://github.com/aesser11/home-lab/wiki/Ubiquiti