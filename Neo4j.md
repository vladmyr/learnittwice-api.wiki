## Neo4j

### General concept and purpose

At some point of development, it became obvious that using only RDB to query large subsets of data across multiple entities is not efficient and not performant. There were situations when execution a raw query could take a couple of seconds to complete. Later, a decision was made to introduce another database and after a number of trials, Neo4j was chosen.

The role of Postgres is to store all the data in normalized state and the purpose of usage of Neo4j is to have an easy relationship management between those entities stored in Postgres.

Neo4j stores only the primary key of each entity which forms a node, and relations to other nodes which can be interpreted as foreign keys.

### Nodes & Relations

to be added...