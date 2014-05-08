All ephemeral or temporal data is stored in the [Redis](http://redis.io) cache. This data is can either be rebuilt from primary data storage – [MongoDB](http://www.mongodb.org) – or is not deemed mission critical and is regularly saved elsewhere.

There are three main types of data stored in the cache:

* [**Document data**](#document-data) – a small subset of each document is saved to the cache so it can be referenced without having to query the primary data storage (slow). This is also used for existence checking and access control.
* [**Statistics**](#statistics) – aggregated statistics on documents, database and cache requests are counted in cache before regularly written to the database (every hour).
* [**User Data**](#user-data) – user data necessary for API authentication and rate limiting is also stored in the cache.

## Document Data

Ephemeral data for each document is stored in the cache. This contains only a fields from the original document data and is used for a quick reference and linking to other documents.

### {type}:{id}

![foo](https://docs.google.com/drawings/d/19gaaNzZ8jE1GALWdLfXscRUsuPFefEp7YIDNF2v3xGw/pub?w=960&h=720)

http://redis.io/topics/data-types#hashes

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

### recent:{type}

![Recent documents for type](https://docs.google.com/drawings/d/1vzW-Z9gXwsMP-jx-iLzAI5qI7fY_n1zudfCJU0UhKmI/pub?w=960&h=720)

http://redis.io/topics/data-types#lists

## Statistics

### sys:db

![foo](https://docs.google.com/drawings/d/1dcjauEU3yQh-VDhY8U8aSJmyX8FAbtvgqgFGOlpbJNU/pub?w=957&h=225)

http://redis.io/topics/data-types#hashes

### sys:cache

http://redis.io/topics/data-types#hashes

## User Data

### user:{key}