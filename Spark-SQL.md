We do not provide very tight integration with N1QL and Spark SQL right now, but you can use both together very easily right now. In the future we might be able to put the N1QL dialect right into Spark SQL for even tighter control on what gets loaded on the server side.

For now let's look at two easy integrations:

- Create tables from raw json -> suitable when using views and loading full documents
- Create tables from case classes -> easier with N1QL

## Importing Context
If you want to use Spark SQL you need to import everything and spin up a `SQLContext`:

```scala
// Start your spark context
val sc = new SparkContext(sparkConf)

// SQL Context
val sqlContext = new SQLContext(sc)
```

## Generating a SchemaRDD from JSON


## Generating a SchemaRDD from Case Classes
If you are working with N1QL there is a high chance you know the type of format already that you want to expose. Once you've loaded your data you can map it onto a case class which can then be used as a schema.

The following example loads the `name` and `abv` from all beers and then exposes it as a `SchemaRDD`:

```scala
val beers = sc
  .couchbaseQuery(query = Query.simple("SELECT * FROM `beer-sample` WHERE type = \"beer\""))
  .map(row => row.value.getObject("beer-sample"))
  .map(value => Beer(value.getString("name"), value.getDouble("abv")))
```

Now we can create a `SchemaRDD` and register it as a logical table:

```scala
val beerRdd =  sqlContext.createSchemaRDD(beers)
beerRdd.registerTempTable("beers")
```

You can use the `printSchema()` method on the RDD to see if it is mapped properly:

```
root
 |-- name: string (nullable = true)
 |-- abv: double (nullable = false)
```

Finally, we can query our data with Spark SQL. Of course we could do the same using N1QL in this simple example, but imagine you are aggregating data form lots of sources and want to query them in a distributed fashion:

```scala
sqlContext.sql("SELECT name, abv FROM beers WHERE abv > 5.0 ORDER BY abv DESC LIMIT 10").collect().foreach(println)
```

Prints

```
[Norfolk Nog Old Dark Ale,99.99]
[Vetter 33,37.0]
[Tactical Nuclear Penguin,32.0]
[Samuel Adams Utopias MMIV,24.0]
[Raison D'Extra,20.0]
[Tokyo*,18.2]
[Fort,18.0]
[120 Minute IPA,18.0]
[World Wide Stout,18.0]
[Samuel Adams Triplebock 1994,17.0]
```

Don't forget to call `collect()` since the distributed chunks need to be collected, otherwise you'll get some funky ordering and results.

