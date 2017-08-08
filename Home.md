# Background
**Signal Iduna(SI)** is the first customer adopts ITSMA NG, from V2017.04. The following content is to help SI to adopt 2017.07, by re-installing the 2017.07 and migrating data.
# Migration Steps
## 1. Backup DB
|Service|DB folder|Comments|
|----|----|----|
|SM|/var/vols/itom/itsma/itsma-itsma/db/sm|db folder is different between 2017.04 release and 2017.07 release|
|Propel|||
|uCMDB|||
|SMA|N/A|Restore the index by re-index|
|XSP|N/A|There is no XSP in 04 release. It just sync the data from Propel from scratch|
|IDM|N/A|The data will be synced from external LDAP again|

## 2. Install 2017.07 and stop services
Make sure the database user name and password is same as April release when installation.

_Guys, please add how to stop your components here_

## 3. Migrate from 2017.04

### SM
#### 1. Replace 2017.07 database folder with 2017.04 backup data.
Note, 2017.07 database folder is different than 2017.04. The new folder is: /var/vols/itom/itsma/itsma-itsma-db/db/sm
#### 2. Start SM service, make sure the SM connector DB correctly.
#### 3. Start Windows client, Load external unload "CompatibleForNG_SM941to952.unl".
Note, because this unload is small, it can be loaded in Windows client with option "Client side load/unload".
#### 4. System Administration -> Base System Configuration -> Miscellaneous -> System Information Record, in tab "Active Integrations", change URL to the new server.
#### 5. Restart SM service to verify.

### Propel
#### 1. Backup Supplier configuration from 2017.07 release.
　a. Login to propel/launchpad as sysadmin  
　b. Click Supplier  
　c. Backup the supplier information  
　　i. Endpoint  
　　ii. Login name/password  
　　iii. LWSSO domain/LWSSO init string  
Note:  Steps to get password and LWSSO init string if you didn't find somewhere else.
```
kubectl exec -it {propel-propeltool-pod-name} -n {namespace} -c {propel-propeltool-container-name} bash
get_secret "sm_integration_password_secret_key"
get_secret "lwsso_init_string_secret_key"
```
#### 2. Stop all Service Portal pods in 2017.07 release
#### 3. Backup db/propel in 2017.07 release -->(path:/var/vols/itom/itsma/itsma-itsma-db)
```
mv propel propel.bak
```
#### 4. Copy and unzip 2017.04 release database backup file to db folder (/var/vols/itom/itsma/itsma-itsma-db/db/propel) in 2017.07 release
#### 5. change owner and permission of propel folder
```
chown -R itsma:itsma propel
chmod 700 propel
```
#### 6. Remove file propel/postgresql.initialized

#### 7. Migrate database to 2017.07 release
　a. Start propel-postgres-configmap.yaml and propel-postgres.yaml
```
kubectl create -f propel-postgres-configmap.yaml
kubectl create -f propel-postgres.yaml
```
　b. Locate to the propel-postgresql pod
```
kubectl exec -it {pod-name} -n {namepaces} -c {container-name} bash

eg:kubectl exec -it propel-postgresql-2659826223-1nnfk -n itsma1 -c postgresql bash
```
　c. Initialize database to get the new database role created
```
cd docker-entrypoint-initdb.d
source init.sh (NOTE: ignore the errors)
```
　d. Update database owners to new role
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
　e. Exit postgresql pod to master node
```
\q
exit
exit
```

　f. Restart propel-postgres pod
```
kubectl delete -f propel-postgres.yaml
kubectl create -f propel-postgres.yaml
```
#### 8. Reconfig Supplier Information (NOTE: DONOT startup propel-propeltool.yaml) -- in itom-service-portal-2.20.4-release.003/yamls folder

　a. Startup following services
```
kubectl create -f propel-configmap.yaml
kubectl create -f propel-ingress-api.yaml
kubectl create -f propel-ingress-sp.yaml
kubectl create -f propel-rabbitmq.yaml
kubectl create -f propel-portal.yaml
kubectl create -f propel-launchpad.yaml
kubectl create -f propel-catalog.yaml
kubectl create -f propel-catalog-ui.yaml
kubectl create -f propel-diagnostics.yaml
kubectl create -f propel-diagnostics-ui.yaml
kubectl create -f propel-sx.yaml
kubectl create -f propel-sx-ui.yaml
```
　b. Login propel/launchpad to Re-customize your modification on content packs (Note: You can do it in ITSMA tenant since in 2017.07 release, each tenant can have its own content packs)  
　c. Login propel/launchpad to modify supplier information  
　　i. Login propel/launchpad  
　　ii. Click Supplier  
　　iii. Modify the supplier's Endpoint , integration user/password, lwsso related information if necessary
#### 9. Restart propel-sx pod
#### 10. Start other services
　a. Run the following steps in itom-service-portal-2.20.4-release.003/yamls folder
```
kubectl create -f propel-autopass-config.yaml
kubectl create -f propel-autopass-import-license.yaml
kubectl create -f propel-autopass-ui.yaml
kubectl create -f propel-bpm.yaml
kubectl create -f propel-bpm-ui.yaml
kubectl create -f propel-external-entities-ui.yaml
kubectl create -f propel-ganglia-gmetad.yaml
kubectl create -f propel-ganglia-gmond.yaml
kubectl create -f propel-ganglia-ui.yaml
kubectl create -f propel-idm-admin.yaml
kubectl create -f propel-notification.yaml
kubectl create -f propel-search.yaml
kubectl create -f propel-survey.yaml
kubectl create -f propel-survey-ui.yaml
kubectl create -f propel-subscription-ui.yaml
kubectl create -f propel-analytics.yaml
kubectl create -f propel-propeltool.yaml
```
　b. Run the following steps in itom-service-portal-ui-2.20.4-release.003/yamls folder
```
kubectl create -f propel-ingress-sp-ui.yaml
kubectl create -f propel-sx-client-ui.yaml
```
#### 11. Do Re-index
　a. Locate to catalog pod  
　b. Run the following steps
```
source /bin/secret.sh
declare_secret "RABBIT_PASS" "ITOM_ITSMA_DB_PASSWORD"
export RABBITMQ_PASSWORD=$(get_itsma_secret "RABBIT_PASS")
export RABBIT_PASS=$(get_itsma_secret "RABBIT_PASS")
export SP_DB_PASSWORD=$(get_itsma_secret "ITOM_ITSMA_DB_PASSWORD")
declare_secret "PROPEL_DIAGNOSTICS_TRANSPORT_PWD" "IDM_TRANSPORT_USER_PASSWORD" "SX_CATALOG_TRANSPORT_USER_PASSWORD" "IDM_ADMIN_PASSWORD"(NOTE:ignore some empty information)
export DIAGNOSTICS_TRANSPORT_PASSWORD=$(get_itsma_secret "PROPEL_DIAGNOSTICS_TRANSPORT_PWD")
export IDM_TRANSPORT_USER_PASSWORD=$(get_itsma_secret "IDM_TRANSPORT_USER_PASSWORD")
export SX_CATALOG_TRANSPORT_USER_PASSWORD=$(get_itsma_secret "SX_CATALOG_TRANSPORT_USER_PASSWORD")
export ADMIN_PASSWORD=$(get_itsma_secret "IDM_ADMIN_PASSWORD")
declare_secret "SEARCH_TRANSPORT_USER_PASSWORD"
export SEARCH_TRANSPORT_USER_PASSWORD="SEARCH_TRANSPORT_USER_PASSWORD"
export CID=`hostname -f`
java -jar catalog.jar reindex config.yml (path:/opt/hp/propel/catalog)
```
### uCMDB

## 4. Start services on 2017.07

_Guys, please add how to start your components here_