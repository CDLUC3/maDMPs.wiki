# maDMPs ontology

As part of the machine actionable DMPs (maDMPs) project we have begun loading data from various systems (see the `lib/services/` directory for a list) into a graph database. The purpose of this exercise is to allow us to explore relationships between data from these disparate systems and expose opportunities to connect and share information.

## Technology and terminology

The maDMPs graph model is hosted on an instance of Neo4j. We use the Cypher query language [(quick reference card)](https://neo4j.com/docs/cypher-refcard/current/) and their [terminology](https://neo4j.com/docs/developer-manual/current/introduction/graphdb-concepts/) for describing the system. 

## Graph diagram

![](https://github.com/CDLUC3/maDMPs/blob/master/docs/graph_diagram.png)

