# Database (Relational)

## Cardinality 

* one-to-one
* one-to-many (whose reversal is many-to-one) 
* many-to-many

## PK vs Index

* There can only be one PK, but zero, one, or multiple indexes
* PK must be unique. Index entries can be duplicate
* PK is embedded in may table data, often dictating the order of the actual data. Indexes are stored separately and contain pointers to the actual data. 

## Locking

* **Pessimistic locking** Explicit locking the database record while the transaction is running. Causes **contention**.
* **Optimistic locking** At transaction start, take note of the version number (o timestamp or hash) or the record. Before updating, ensure that the row hasn't changed. If it has, abort the transaction.

##

## Normalization Forms

1. **First** The domain of each attribute contains only atomic values, and the value of each attribute contains only a single value from that domain.
1. **Second** No non-prime attribute in the table is functionally dependent on a proper subset of any candidate key.
1. **Third** Every non-prime attribute is non-transitively dependent on every candidate key in the table. The attributes that do not contribute to the description of the primary key are removed from the table. In other words, no transitive dependency is allowed.
1. **Fourth** Every non-trivial multivalued dependency in the table is a dependency on a superkey.
1. **Fifth** Every non-trivial join dependency in the table is implied by the superkeys of the table.

# Database (NoSQL)

|Type |  Description | Examples |
|-----|--------------|----------|
|Key-Value Store | Has a Big Hash Table of keys & values| Riak, Amazon S3 (Dynamo), BerkleyDB |
|Document-based Store | Stores documents made up of tagged elements | CouchDB, MongoDB |
|Column-based Store | Each storage block contains data from only one column | HBase, Cassandra|
|Graph-based | A network database that uses edges and nodes to represent and store data | Neo4J|

# REST

## Characteristics of REST

* **Uniform Interface**
* **Stateless**
* **Cacheable**
* **Client-Server**
* **Layered System**
* **Code on Demand (optional)**

# Non Functional Requirements (NFR)
Criteria that can be used to judge the operation of a system, rather than specific behaviors


* **Performance** is a raw measure of work done, in response time or TPS. More tiers can increase response time, but can increase throughput
* **Scalability** is the ability to support quality of service as system load increases.
  * **Vertical scaling** means adding resources such as memory, processor speed, networking hardware, etc. 
  * **Horizontal scaling** means adding parallel redundant components to a system.
  * Adding tiers increases the components at which horizontal and vertical scaling can occur, so multi-tier systems scale better for performance, availability, etc.
* **Reliability** measures integrity and consistency of the application and all its transactions. A system that loses messages would be unreliable. If a system has a single point of failure, then the system is only as reliable as the hardware and software at that point.
  * Adding tiers increases complexity, which may decrease reliability. However, multi-tier architectures support redundant processors, which may increase reliability.
* **Availability** An architecture that supports redundant modules will be more reliable. Highly available systems tend to be multi-tiered. Horizontal scaling can add redundant load-balanced components which will increase availability.
* **Maintainability** is the ability to correct flaws in the system without impacting other components of the system. Decomposing a system into separate tiers may make maintenance on any layer easier.
* **Extensibility** is the ability to add functionality or modify existing functionality without impacting existing functionality. Decomposing a system into separate tiers may make extensibility on any layer easier.
* **Manageability** is the ability to ensure the quality of service as it runs: monitoring activity, reconfiguring, deploying and undeploying. Separating concerns into different tiers may make manageability of a given tier easier, or management of the whole system more difficult.
* **Security** involves protecting the system from being compromised. It includes concerns of confidentiality and data integrity, but also relates to Denial of Service attacks.
* **Usability**
* **Legal and IP**
* **Esthetics**