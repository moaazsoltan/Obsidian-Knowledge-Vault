---
tags:
aliases:
created: 2026-02-19 06:30:31
modified: 2026-02-27 17:32:17
visit-later: true
parent:
uid:
---
> Doesn't matter which you use but matters using what is optimal


NoSQL databases tend to be fairly unique and are used for more niche purposes. Some of the main differences between SQL and NoSQL databases are:
1. NoSQL databases are usually non-relational, SQL databases are usually [relational](https://cloud.google.com/learn/what-is-a-relational-database) (we'll talk more about what this means later).
2. SQL databases usually have a defined schema, NoSQL databases usually have dynamic schema.
3. SQL databases are table-based, NoSQL databases have a variety of different storage methods, such as document, key-value, graph, wide-column, and more.


Redis: caching in memory data for Super low latency access. Used in caching layer
Elastic search: made for dynamic search and aggregation. ebay search bar
firebase: Realtime mobile abs. backend as a service
Dynamo: storage large amounts of data. Denormalise data. 


## Types of NoSQL Databases

- [Document Database](https://en.wikipedia.org/wiki/Document-oriented_database)
- [Key-Value Store](https://en.wikipedia.org/wiki/Key%E2%80%93value_database)
- [Wide-Column](https://en.wikipedia.org/wiki/Wide-column_store)
- [Graph](https://en.wikipedia.org/wiki/Graph_database)

A few of the most popular NoSQL databases are:

- [MongoDB](https://en.wikipedia.org/wiki/MongoDB)
- [Cassandra](https://en.wikipedia.org/wiki/Apache_Cassandra)
- [CouchDB](https://en.wikipedia.org/wiki/Apache_CouchDB)
- [DynamoDB](https://en.wikipedia.org/wiki/Amazon_DynamoDB)
- [ElasticSearch](https://www.elastic.co/)

## SQLite vs. PostgreSQL

Personally, SQLite and PostgreSQL are my favorites from the list above. Postgres is a very powerful, open-source, production-ready SQL database. SQLite is a lightweight, embeddable, open-source database. I usually choose one of these technologies if I'm doing SQL work.

SQLite is a serverless database management system (DBMS) that has the ability to run within applications, whereas PostgreSQL uses a Client-Server model and requires a server to be installed and listening on a network, similar to an HTTP server.

See a full [comparison here](https://db-engines.com/en/system/PostgreSQL%3BSQLite).