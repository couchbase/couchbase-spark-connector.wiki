I'm pretty sure you want to read data from Couchbase, right? The following methods are currently supported:

- Reading documents through `get`
- Reading rows through `views`

We are working on adding support for:

- Reading data through `N1QL`
- Reading rows through `spatial views`

## Importing the Context
In order to get access to all those methods you need to have the context methods imported:

```scala
import com.couchbase.spark._
```

**Do not forget this, otherwise the methods shown below will not be found.**

## Reading Documents By ID
To make it as easy as possible, every time you have access to a `RDD[String]` you can use it to load documents where the strings are the document IDs. Strictly speaking, it's like a map from `RDD[String]` to `RDD[D <: Document[_]]`. Now what does this mean? You also need to provide the target document type. These are the regular document types supported by the Java SDK. **Do not forget to provide the document type, otherwise your next operations will work on Nothing**.

Here is how to read 3 documents and print them:

```scala
val data = sc
  .parallelize(Seq("id1", "id2", "id3"))
  .couchbaseGet[JsonDocument]()
  .collect()
```

You can also access the `couchbaseGet` directly from the context:

```scala
val data = sc
  .couchbaseGet(ids = Seq("id1", "id2", "id3"))
  .collect()
```

## Reading Data through Views