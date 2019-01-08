GLOS has also deployed an instance of the IOOS-compliant 52 N SOS server for ingestion, management and communication of non-federally owned sensors.

* Data Types, QA/QC, Metadata

  Same as [OBS DB](https://github.com/glos/Documentation/wiki/ObsDB).

* Management 

  Sensor Web Harvester is used to harvest observation data every 12 minutes from XML files placed in the 52N ingest folder. These XML files are currently copied to the 52N ingest folder by the same cron process used to manage ingestion of OBS DB data. As GLOS transitions away from use of the OBS DB, SWH will be pointed directly to the GLOS ftp directory receiving XML files from data buoys, and the Buoy and Model Status page updated to reflect 52N harvests instead of OBS DB.

* Backups

   The 52N SOS data store is not currently backed up as all observations are duplicates of those in the OBS DB. As GLOS transitions away from the use of the OBS DB, the weekly backup process will be updated to drop the OBS DB and include the 52N SOS store. The backup strategy may be expanded to include daily Veeam snapshots of the virtual machine hosting 52N.

* Archiving

  The 52N SOS data store is not currently archived because all observations are duplicates of those already archived from the OBS DB. As GLOS completes its transition away from OBS DB, the archive process will adjust to stream non-federally owned near real-time data to NCEI through the 52N SOS store instead of OBS DB.
Data Access: Sensor data in the 52N SOS data store are exposed through the OGC SOS service implemented in the IOOS 52N SOS reference package.
