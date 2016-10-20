One of GLOS's most valuable assets is GLCFS model output. Its nowcast data update 4 times a day (6 hrs files). GLOS takes those files and serves them as aggregation on TDS.

Due to various reasons, it's possible certain 6 hrs files could be missing, which causes gaps on TDS aggregation. In order to compensate this flaw, GLERL and GLOS have made the agreement that 50 days netcdf files should be created and sent to GLOS periodically. Therefore, all gaps shall be covered if we safely replace 6 hrs file with 50-days files in the same time period.

Every 50 days, these files will be created and uploaded on GLERL server. A courtesy email will be sent to GLOS contact (dmac@glos.us) from Greg Lang at GLERL accordingly.

On GLOS storage server, you will need to download these files under GLCFS/Archive/Year folder, for 2016, it will be GLCFS/Archive/2016/

Then you will need to remove all 6 hrs files in this period under GLCFS/ Nowcast and copy those 50 days files over. Make sure you compare the start timestamp and end timestamp among those files. The naming convention of GLCFS NetCDF file could be used as the guide.

Once the replacement is done, you may want to restart TDS server to make the change effective immediately otherwise odd could occur on TDS end.
