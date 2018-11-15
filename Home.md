## the lterwg-som wiki

### key file version 2 

#### new features and checks wish list:
* project id detail in the hmgzd notes [(see also issue #35)](/lter/lterwg-som/issues/35)
* units for variables such as clay content, which can be decimal fraction or percent fraction
* [resolve soc vs. c_tot - issue #12](/lter/lterwg-som/issues/12)
* [date conversion - issue #40](/lter/lterwg-som/issues/40)
* [experiment and treatment levels to homog output - issues #13](/lter/lterwg-som/issues/13)
* elevate quality control:
  + [non-decimal degrees in lat-lon](/lter/lterwg-som/issues/35) [(see also issue #34)](/lter/lterwg-som/issues/34)
  + strings and weird characters [(see also issue #34)](/lter/lterwg-som/issues/34)
  + force numerical data types where expected [(see also issue #34)](/lter/lterwg-som/issues/34)
  + future has_experiments exist input in location tab cannot be null
  + control ID in location tab must not be null IF has_experiments exist
  + [add min and max values to key file](/lter/lterwg-som/issues/51)
* [modified at timestamp to key file](/lter/lterwg-som/issues/48)
* [content of key files in a version controlled system](/lter/lterwg-som/issues/49)


#### processing notes:
* add a sleep step before each iteration of touching a google file to help reduce errors
* take a snapshot of the Google Drive before each batch step (Julien will check with Nick)
* general workflow:
  1. back up Google Drive: snapshot 0
  2. batch update key files to version 2 format
  3. edit each key file
  4. back up Google Drive: snapshot 1
  5. remove all homogenized products except the modified key file
  5. batch re-homogenize all data packages