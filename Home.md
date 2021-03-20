# How the library works
This library uses [Shapeless](https://github.com/milessabin/shapeless) and _Type Class_ derivations to allow transformation between different types. 

There are an ADT `SqlType` and two _Type Classes_ in the Core of the library, and specification of those _Type Classes_ in each module, allowing automatic transformations (`CustomType <-> SqlType <-> CustomType`) between types from modules.

## How to add a new type
This is a guide on [how to add a new type to the library](https://data-tools.github.io/big-data-types/docs/CreateNewType.html)

---

Actually, there are transformations between Scala types (and Case Classes), [BigQuery](https://cloud.google.com/bigquery) and [Apache Spark](https://spark.apache.org/)
