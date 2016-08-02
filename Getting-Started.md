# Standalone HBase

This guide describes the setup of a standalone HBase instance running against the local filesystem.

###  JDK Version Requirements

|HBase Version   |JDK 6   |JDK 7   |JDK 8  |
|---|---|---|---|
| 0.98  | yes  | yes  | Running with JDK 8 works but is not well tested. Building with JDK 8 would require removal of the deprecated remove() method of the PoolMap class and is under consideration. See HBASE-7608 for more information about JDK 8 support.  |
| 0.94  | yes  | yes  | N/A  |


