# Standalone HBase

This guide describes the setup of a standalone HBase instance running against the local filesystem.

###  JDK Version Requirements

|HBase Version   |JDK 6   |JDK 7   |JDK 8  |
|---|---|---|---|
| 0.98  | yes  | yes  | Running with JDK 8 works but is not well tested. Building with JDK 8 would require removal of the deprecated remove() method of the PoolMap class and is under consideration. See HBASE-7608 for more information about JDK 8 support.  |
| 0.94  | yes  | yes  | N/A  |

### Procedure: Download, Configure, and Start HBase

###### 1. [Download HBase](http://www.apache.org/dyn/closer.cgi/hbase/)
###### 2. Extract the downloaded file, and change to the newly-created directory.
```
$ tar xzvf hbase-<?eval ${project.version}?>-bin.tar.gz
$ cd hbase-<?eval ${project.version}?>/
```
###### 3. Edit `hbase-env.sh` file: set the `JAVA_HOME` to your java path
###### 4. Edit conf/hbase-site.xml, which is the main HBase configuration file:
```
<configuration>
  <property>
    <name>hbase.rootdir</name>
    <value>file:///home/testuser/hbase</value>
  </property>
  <property>
    <name>hbase.zookeeper.property.dataDir</name>
    <value>/home/testuser/zookeeper</value>
  </property>
</configuration>
```
###### 5. Run `./bin/start-hbase.sh`

### Intermediate - Pseudo-Distributed Local Install



### Advanced - Fully Distributed

