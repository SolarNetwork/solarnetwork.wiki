# SolarNode pushing data to SolarNet

Typically a SolarNode device collects data from various devices and [stores the data locally][local-storage]. That data isn't meant to stay on the node very long, however. After being stored locally, it is meant to get pushed up into the SolarNet cloud "in the near future". The "near future" can vary based on the type of data being collected, from "within seconds" to "within a few minutes" or nearly anything at all. If the SolarNode device has limited internet connectivity, the "near future" might actually be quite some time away.

# Periodic bulk data upload

The typical method for data to get pushed up into SolarNet is via the [net.solarnetwork.node.BulkUploadService][BulkUploadService] API. The [net.solarnetwork.node.upload.bulkjsonwebpost][bulkjsonwebpost] plug-in provides [an implementation][BulkJsonWebPostUploadService] of that service. That plug-in provides a [periodic job][DatumDaoBulkUploadJob] that queries the local data store for `Datum` objects and then pushes them up to SolarNet using the [SolarIn API][bulk-upload-api].

After data has been uploaded to SolarNet successfully, it remains in the local database until [another periodic job][data-clean-job] runs and deletes data that has already been uploaded.

# Metadata

SolarNode also supports storing and retrieving metadata attached to _source ID_ values. Recall that every _datum_ in SolarNetwork has a required `sourceId` property. The [net.solarnetwork.node.DatumMetadataService][DatumMetadataService] API allows plug-ins to manipulate this source ID level metadata. Unlike datum data, however, metadata is not persisted locally because it is not meant to change much over time.

To give an example of using metadata, the [CurrentCost power meter][CCDatumDataSource] allows users to _tag_ the source ID as _consumption_ or _generation_, which can be helpful if you have two devices capturing data, one at a meter box, measuring load, and one at the AC output of a PV inverter, measuring generation. Conceptually, that class does this:

```java
String sourceId = getSourceId(); // e.g. "Meter"

// associate consumption/generation tags with this source
GeneralDatumMetadata sourceMeta = new GeneralDatumMetadata();
if ( isTagConsumption() ) {
	sourceMeta.addTag("consumption");
} else {
	sourceMeta.addTag("power");
}

// post metadata to SolarNet
DatumMetadataService service = getDatumMetadataService();
service.addSourceMetadata(sourceId, meta);
```

The [net.solarnetwork.node.upload.bulkjsonwebpost][bulkjsonwebpost] plug-in provides [an implementation][JsonDatumMetadataService] of the `DatumMetadataService` service.

  [local-storage]: SolarNode-Local-Storage
  [BulkUploadService]: https://github.com/SolarNetwork/solarnetwork-node/blob/master/net.solarnetwork.node/src/net/solarnetwork/node/BulkUploadService.java
  [BulkJsonWebPostUploadService]: https://github.com/SolarNetwork/solarnetwork-node/blob/master/net.solarnetwork.node.upload.bulkjsonwebpost/src/net/solarnetwork/node/upload/bulkjsonwebpost/BulkJsonWebPostUploadService.java
  [bulkjsonwebpost]: https://github.com/SolarNetwork/solarnetwork-node/tree/master/net.solarnetwork.node.upload.bulkjsonwebpost
  [DatumDaoBulkUploadJob]: https://github.com/SolarNetwork/solarnetwork-node/blob/master/net.solarnetwork.node/src/net/solarnetwork/node/job/DatumDaoBulkUploadJob.java
  [data-clean-job]: https://github.com/SolarNetwork/solarnetwork-node/blob/1.4.0/net.solarnetwork.node/src/net/solarnetwork/node/job/DatumDaoCleanerJob.java#L76
  [DatumMetadataService]: https://github.com/SolarNetwork/solarnetwork-node/blob/master/net.solarnetwork.node/src/net/solarnetwork/node/DatumMetadataService.java
  [CCDatumDataSource]: https://github.com/SolarNetwork/solarnetwork-node/blob/master/net.solarnetwork.node.datum.currentcost/src/net/solarnetwork/node/datum/currentcost/CCDatumDataSource.java
  [bulk-upload-api]: SolarIn-API#bulk-upload-json-datum
  [JsonDatumMetadataService]: https://github.com/SolarNetwork/solarnetwork-node/blob/master/net.solarnetwork.node.upload.bulkjsonwebpost/src/net/solarnetwork/node/upload/bulkjsonwebpost/JsonDatumMetadataService.java
