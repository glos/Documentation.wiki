### Buoys and other Near-Realtime Observations

GLOS obtains near-realtime data from data providers (PIs) as XML files either through FTP pushes to our data store or in some cases we will extract or scrape data from the provider site.

Observations from a subset of the near real-time sensors streaming into the [OBS DB](https://github.com/glos/Documentation/wiki/ObsDB) are streamed in turn into netCDF files stored in the THREDDS/TDS catalog. These files drive the data in our [GLOS Data Portal](https://portal.glos.us) as well as the initial version of the GLOS Western Lake Erie Basin [HABs Data Portal[(http://habs.glos.us/map/), a rapidly-deployed specialized portal that is architected around netCDF data. 

* Buoy and fixed station (e.g., HABs sondes, meteorological stations) observational data is made available
  * in our [TDS](http://tds.glos.us/thredds/buoys/glos_buoys.html) repository in .nc format.  Submissions are also submitted to the [NOAA National Centers for Environmental Information (NCEI)](https://www.ngdc.noaa.gov/).  We also retain QC test files on TDS.
  * in our Observations (Obs) database (SQL)
  * to end users via our [GLOS Data Portal](https://portal.glos.us)
  * to end users via our [Great Lakes Buoys](https://glbuoys.glos.us/) product

* In-situ Water Temperature
  MTRI provides annual data from their two Keweenaw thermistor strings (North Keweenaw Waterway and South Keweenaw Waterway). Data is provided on [TDS](http://tds.glos.us/thredds/mtri/water_temp_in_situ.html) and accessible through the [GLOS Data Portal](https://portal.glos.us).

* [IOOS Inventory](https://drive.google.com/open?id=16A45ntx1snPutQK4x5qWVqsrUITM99Tc) - December 2018

* Gliders
  
  GLOS partners also collect data on glider missions. The glider data are submitted directly to the [IOOS Glider DAC (Data Assembly Center)](https://gliders.ioos.us/). Glider data is currently accessible via the [GLOS Data Portal](https://portal.glos.us).

_See also: [Server and Backend Documentation](https://github.com/glos/Documentation/wiki/Server-and-Backend-Documentation) for PI Cookbook and Metadata submission_