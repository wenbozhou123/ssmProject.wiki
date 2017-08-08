### Propel
#### 1. Stop using system 2017.04 for minutes (all db data be mounted and no processing data).
#### 2. Login 2017.07 release propel/launchpad to backup supplier information.
　a. Login to propel/launchpad  
　b. Click Supplier  
　c. Backup the supplier information    
　　i. Endpoint  
　　ii. Login name/password (SM intgAdmin and its password -- ask suite what's the new password)  
　　iii. LWSSO domain/init string (this is the same when you installing the 2017.07 release)  
#### 3. Backup SP database files db/propel in 2017.04 -->(path:/var/vols/itom/itsma/itsma-itsma)
```
tar -cvf propel_db.tar propel/*
```
#### 4. Stop all Service Portal pods in 2017.07 release
#### 5. Backup db/propel in 2017.07 release -->(path:/var/vols/itom/itsma/itsma-itsma-db)
```
mv propel propel.bak
```
#### 6. Copy database backup file propel_db.tar to db folder in 2017.07 release
#### 7. Unzip propel_db.tar in db folder
```
tar -xvf propel_db.tar
```
#### 8. change owner and permission of propel folder
```
chown -R itsma:itsma propel
chmod 700 propel
```
#### 9. Remove file propel/postgresql.initialized
#### 10. Start propel-postgres-configmap.yaml and propel-postgres.yaml
```
kubectl create -f propel-postgres-configmap.yaml
kubectl create -f propel-postgres.yaml
```
#### 11. Locate to propel postgresql pod to setup the database for 2017.07 release
　a. Locate to the postgresql pod
```
kubectl exec -it {pod-name} -n {namepaces} -c {container-name} bash

eg:kubectl exec -it propel-postgresql-2659826223-1nnfk -n itsma1 -c postgresql bash
```
　b. Initialize database to get the new database role created
```
cd docker-entrypoint-initdb.d
source init.sh (NOTE: ignore the errors)
```
　c. Update database owners to new role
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
　d. Exit postgresql pod to master node
```
\q
exit
exit
```
#### 12. Startup Service Portal for setting up supplier with new SM (NOTE: DONOT startup propel-propeltool.yaml) -- in itom-service-portal-2.20.4-release.003/yamls folder
　a. Restart propel-postgres pod
```
kubectl delete -f propel-postgres.yaml
kubectl create -f propel-postgres.yaml
```
　b. Startup some service pods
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
#### 13. Login propel/launchpad to Re-customize your modification on content packs
#### 14. Login propel/launchpad to modify supplier information is necessary
　a. Login propel/launchpad  
　b. Click Supplier  
　c. Modify the supplier's Endpoint , integration user/password, lwsso related information if necessary
#### 15. Restart propel-sx pod
#### 16. Start other services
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
#### 17. Do Re-index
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
----------
#### tips
if you can not get SM password and  LWSSO init string,then you can Locate to the propel-propeltool pod to getting them. 
 
run the following steps
```
kubectl exec -it {propel-propeltool-pod-name} -n {namespace} -c {propel-propeltool-container-name} bash
get_secret "sm_integration_password_secret_key"
get_secret "lwsso_init_string_secret_key"
```
