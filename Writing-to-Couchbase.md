Like you can read from Couchbase, you can also store data into couchbase. We are working on expanding that functionality in the future, but for now you can:

- Store any kind of `RDD[Document[_]]` directly.
- Store `PairRDD` data where the document type is inferred.

## Store Documents
The easiest way is to store documents directly. If you have a supported RDD of type `RDD[Document[_]]`, for example an `RDD[JsonDocument]` you can save it like:

```scala
val doc1 = JsonDocument.create("doc1", JsonObject.create().put("some", "content"))
val doc2 = JsonArrayDocument.create("doc2", JsonArray.from("more", "content", "in", "here"))

val data = sc
  .parallelize(Seq(doc1, doc2))
  .saveToCouchbase()
```

This method is using the underlying `upsert` method of the SDK. As with reading, you can omit the bucket name on the `saveToCouchbase` method if only one bucket is configured.

## Store Pairs