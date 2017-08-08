### Propel
#### 1.Stop using system 2017.04 for minutes (all db data be mounted and no processing data).
#### 2.Login 2017.07 release propel/launchpad to backup supplier information.
a. Login to propel/launchpad  
b. Click Supplier  
c. Backup the supplier information  
- Endpoint  
- Login name/password (SM intgAdmin and its password -- ask suite what's the new password)  
- LWSSO domain/init string (this is the same when you installing the 2017.07 release)  
#### 3.Backup SP database files db/propel in 2017.04 -->(path:/var/vols/itom/itsma/itsma-itsma)
```
tar -cvf propel_db.tar propel/*
```
#### 4.Stop all Service Portal pods in 2017.07 release
#### 5.Backup db/propel in 2017.07 release -->(path:/var/vols/itom/itsma/itsma-itsma-db)
```
mv propel propel.bak
```
#### 6.Copy database backup file propel_db.tar to db folder in 2017.07 release
#### 7.Unzip propel_db.tar in db folder
```
tar -xvf propel_db.tar
```
#### 8.change owner and permission of propel folder
```
chown -R itsma:itsma propel
chmod 700 propel
```
#### 9.Remove file propel/postgresql.initialized
#### 10.Start propel-postgres-configmap.yaml and propel-postgres.yaml
```
kubectl create -f propel-postgres-configmap.yaml
kubectl create -f propel-postgres.yaml
```
#### Locate to propel postgresql pod to setup the database for 2017.07 release
##### 1.Locate to the postgresql pod
```
kubectl exec -it {pod-name} -n {namepaces} -c {container-name} bash

eg:kubectl exec -it propel-postgresql-2659826223-1nnfk -n itsma1 -c postgresql bash
```
##### 2.Initialize database to get the new database role created
```
cd docker-entrypoint-initdb.d
source init.sh (NOTE: ignore the errors)
```
##### 3.Update database owners to new role
```
su postgres
psql
alter database analytics owner to serviceportalbackend;
alter database bpmdb owner to serviceportalbackend;
alter database dashboarddb owner to serviceportalbackend;
alter database jumpstart owner to serviceportalbackend;
alter database notificationdb owner to serviceportalbackend;
alter database sxdb owner to serviceportalbackend;
alter database catalog owner to serviceportalbackend;
grant analytics to serviceportalbackend;
grant bpmuser to serviceportalbackend;
grant catalog to serviceportalbackend;
grant dashboard to serviceportalbackend;
grant notification to serviceportalbackend;
grant jumpstart to serviceportalbackend;
grant sxuser to serviceportalbackend;
```