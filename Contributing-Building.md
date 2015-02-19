If you want to contribute and/or build the connector, you can find more information about that here.

## Building The Connector
The connector uses sbt, so the easiest way to grab the latest version is to check it out from source and then publish it to your local maven repository:

```
$ sbt publish-m2
...
[info] Done packaging.
[info] 	published couchbase-spark-connector_2.10 to ~/.m2/repository/com/couchbase/client/couchbase-spark-connector_2.10/1.0.0-SNAPSHOT/couchbase-spark-connector_2.10-1.0.0-SNAPSHOT.pom
[info] 	published couchbase-spark-connector_2.10 to ~/.m2/repository/com/couchbase/client/couchbase-spark-connector_2.10/1.0.0-SNAPSHOT/couchbase-spark-connector_2.10-1.0.0-SNAPSHOT.jar
[info] 	published couchbase-spark-connector_2.10 to ~/.m2/repository/com/couchbase/client/couchbase-spark-connector_2.10/1.0.0-SNAPSHOT/couchbase-spark-connector_2.10-1.0.0-SNAPSHOT-sources.jar
[info] 	published couchbase-spark-connector_2.10 to ~/.m2/repository/com/couchbase/client/couchbase-spark-connector_2.10/1.0.0-SNAPSHOT/couchbase-spark-connector_2.10-1.0.0-SNAPSHOT-javadoc.jar
```

## Contributing
For now please just submit a pull request to the repository here. There is a good chance that we'll move it to [gerrit](http://review.couchbase.org) once it hit a GA release.

Also, you can find more information [here](http://www.couchbase.com/wiki/display/couchbase/Contributing+Changes) on contributing and CLA.