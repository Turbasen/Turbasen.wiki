All ephemeral or temporal data is stored in the [Redis](http://redis.io) cache. This data is can either be rebuilt from primary storage – [MongoDB](http://www.mongodb.org) – or is not deemed mission critical and is regularly saved elsewhere.

`Warning` cache data is not written persistently to disk – and hence any data stored in the cache can be lost. No guarantees given. 

## Document Data

Ephemeral data for each document is stored in the cache. This contains only a fields from the original document data and is used for a quick reference and linking to other documents.

| field | comment |
|-------|---------|
| tilbyder | Quick reference for access control | 
| endret | Quick reference for HTTP caching | 
| checksum | Quick reference for HTTP caching | 
| status | Quick reference for access control | 
| navn | Quick reference for inline API expansion | 
| områder | Quick reference for linking | 
| steder | Quick reference for linking | 
| bilder | Quick reference for linking | 
| grupper | Quick reference for linking | 

### {type}:{id}



http://redis.io/topics/data-types#hashes

### recent:{type}

http://redis.io/topics/data-types#lists

## Statistics

### sys:db

http://redis.io/topics/data-types#hashes

### sys:cache

http://redis.io/topics/data-types#hashes