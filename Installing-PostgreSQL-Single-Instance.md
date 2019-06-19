## Background
* Setting PostgreSQL in single instance mode
* No standby server

### Requirement
* Docker Swarm Server
* Getting Setup file from Repository,

        git clone Justio-Cluster-Server
        cd Justio-Cluster-Server/Postgresql-Single

### Installation Step
* Edit docker-stack.yml to customize the setting which include,
    * Postgres_user login
    * Postgres login password

* Create the require directory and label

        chmod +x pgsetup.sh && ./pgsetup.sh

* Deploy PosgreSQL
 
        docker stack deploy -c docker-stack.yml pg
