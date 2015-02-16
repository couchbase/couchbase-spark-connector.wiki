Count some stuff on beers in beer-sample and store the results.

```scala
    val conf = new SparkConf()
      .set("couchbase.bucket", "beer-sample")
      .setMaster("local")
      .setAppName("test")

    val sc = new SparkContext(conf)

    // Load all descriptions from the beers and grab their IDs
    val beerDescriptions = sc
      .couchbaseView(ViewQuery.from("all", "all"))
      .map(row => row.id)
      .couchbaseGet[JsonDocument]
      .filter(doc => doc.content().getString("description") != null)
      .map(doc => (doc.id(), doc.content().getString("description")))
      .cache()

      val mostWords = beerDescriptions
        .mapValues(desc => desc.split(" ").length)
      .map(doc => doc.swap)
      .sortByKey(false)
      .max()

    val longestDesc = beerDescriptions
      .mapValues(desc => desc.length)
      .map(doc => doc.swap)
      .sortByKey(false)
      .max()

    val bucket = CouchbaseConnection().bucket(CouchbaseConfig("127.0.0.1", "default", ""))

    bucket.upsert(JsonDocument.create("results", JsonObject.create()
      .put("mostWords", JsonObject.create().put("count", mostWords._1).put("doc", mostWords._2))
      .put("longestDesc", JsonObject.create().put("count", longestDesc._1).put("doc", longestDesc._2))
    ))
```

some fun with raw json and SQL (not N1QL):

```scala
 val sc = new SparkContext(conf)
 
    val sqlContext = new SQLContext(sc)
 
    val beers = sqlContext.jsonRDD(sc
      .couchbaseView(ViewQuery.from("all", "all"))
      .map(row => row.id)
      .couchbaseGet[RawJsonDocument]
      .map(doc => doc.content()))
 
    beers.printSchema()
 
    beers.registerTempTable("beers")
 
    val strongBeers = sqlContext.sql("SELECT name, abv FROM beers WHERE abv > 5.0 ORDER BY abv DESC LIMIT 10")
```
