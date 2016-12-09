# Database

## PK vs Index

* There can only be one PK, but zero, one, or multiple indexes
* PK must be unique. Index entries can be duplicate
* PK is embedded in may table data, often dictating the order of the actual data. Indexes are stored separately and contain pointers to the actual data. 

## Locking

* **Pessimistic locking** Explicit locking the database record while the transaction is running
* **Optimistic locking** At transaction start, take note of the version number (o timestamp or hash) or the record. Before updating, ensure that the row hasn't changed. If it has, abort the transaction.

# REST

## Characteristics of REST

* **Uniform Interface**
* **Stateless**
* **Cacheable**
* **Client-Server**
* **Layered System**
* **Code on Demand (optional)**

# Non Functional Requirements (NFR)