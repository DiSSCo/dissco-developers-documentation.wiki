This wikipage is dedicated to a checklist for deploying a new release on Acceptance environment.
The complexity of the release depends on the nature of it.
When datamodels have changed the impact is bigger than when we only need to deploy a new latest version.
Breaking datamodel changes impact is even bigger as we need to clear existing data.
For Acceptance environment, we make the assumption that we can remove all data and start fresh with a new breaking release.
We will re-ingest the data after the release has been finished.

# _(Breaking release)_ Clean data from database/elastic/mongoDB
Clean up relevant data from data storage layer.
This could be in three places depending on the data, the database, elasticsearch index and/or mongoDB.
Not all objects are stored in all three storage solutions.
For example DigitalSpecimen data is stored in all three but MAS information is stored in the database and MongoDB.
So breaking changes in the datamodel of the DigitalSpecimen needs to be changed in all three solution, MAS only in two.
Breaking changes do not include additions as we can always add additional attributes, but structural changes in the existing model do require a purge of storage.

## Database purge
To purge data from the database we can do a Truncate of the table. 
Only in very few instances we need to fully drop the table.
However, we truncate because the datamodel in the JsonB column had changed and is no longer compatible with the new model.
Truncating can be done through your favourite DB IDE with a [Truncate command](https://w3schools.com/sql/sql_ref_drop_table.asp).

## Elastic search Index purge 
Only for the objects DigitalSpecimen, DigitalMediaObject and Annotation is a purge of Elastic necesarry.
To purge data from elasticSearch we can make a port-forward to kibana.
`k port-forward -n elastic service/kibana-kb-http 5601`
We then go to [https://localhost:5601/login?next=%2Fapp%2Fhome](https://localhost:5601/login?next=%2Fapp%2Fhome) (Ignore the cert warning) and login with the credentials.
We can now use Kibana (Stack Management -> Index Management).

## MongoDB Index purge
In MongoDB we store versions for our objects.
For almost all objects we publish new versions on changes.
To purge all old version (in the old data model) we can drop the Collection.
This is the fastest way to remove all the data, however it does require us to recreate the Collection.
So recreate the Collection and add the indices ([see Setup indices for mongdb](https://github.com/DiSSCo/dissco-core-deployment/blob/main/installation.md#setup-indices-for-mongodb))
Logging into MongoDB can be done through opening op a port-forward (make sure the mongodb Tunnel is running)
`k port-forward service/mongodb-tunnel 27017`
After the port is opened, you can log in through MongoDB Compass.
Or through CML through a pod on the network, as explained in the Installation guide.

**_(Database changed)_ Database update**

**_(Database changed)_ Elastic update**

- Update deployment files

**_(Breaking release)_ Ingest data**