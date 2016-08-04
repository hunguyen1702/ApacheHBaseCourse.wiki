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
###### 3. Edit `hbase-env.sh` file: uncommented this line and change `JAVA_HOME` to your java path

```
export JAVA_HOME=/your/java/home/path
```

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

###### 1. Stop HBase if it is running

###### 2. Configure HBase

Edit file `conf/hbase-site.xml`:

```
<configuration>
  <property>
    <name>hbase.rootdir</name>
    <value>file:///home/testuser/hbase</value>
  </property>
  <property>
    <name>hbase.cluster.distributed</name>
    <value>false</value>
  </property>
  <property>
    <name>hbase.zookeeper.property.dataDir</name>
    <value>/usr/local/zookeeper</value>
  </property>
  <property>
    <name>hbase.zookeeper.quorum</name>
    <value>testuser</value>
  </property>
</configuration>
```

###### 3. Edit `conf/regionservers`

```
testuser
```

###### 4. Edit `/etc/hosts`

```
[your_ip] testuser
```

###### 5. `./start-hbase.sh`

*Note: your `test_user` must have access right to `/usr/local` folder*

###### 6. Run `jps` command to check that `HMaster` is running

*In HBase newer than 0.98.x, the HTTP ports used by the HBase Web UI changed from `60010` for the Master and `60030` for each RegionServer to `16010` for the Master and `16030` for the RegionServer.*