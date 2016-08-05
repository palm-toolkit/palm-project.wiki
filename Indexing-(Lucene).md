The entities indexing and full-text search capabilities in the PALM system is provided by [Hibernate Search](http://hibernate.org/search/), which combines the  [Apache Lucene](https://lucene.apache.org/) features (indexing and searching) and [Hibernate ORM](http://hibernate.org/orm/) features (entities management). Therefore, the system also supports various Lucene queries for searching particular entities. 

## Purposes

- Enables full-text search capabilities for searching entities from the database.
- Uses in publication's merging process, to compare existing publication entities with the new one, by quickly  retrieved set of existing publications that have similar titles, which will be further evaluated with the new publication.

## Indexing
Each time the database contents are modified without using the systems (E.g. importing new dump or performing database migration). You need to re-index the PALM content. Only perform this once (for indexing existing data in the database) after that the indexing will be done automatically if you add or edit the database content from the PALM system. 

You need to log in as admin to do this. Unfortunately, there is still no GUI for performing this, instead you need to executed this link *[base_url]/palm/data/reindex/all.*