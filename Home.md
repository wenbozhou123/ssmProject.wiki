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