All ephemeral data is stored in the cache – [Redis](http://redis.io). This is either data that can be rebuilt from primary storage – [MongoDB](http://www.mongodb.org) – or data which is not deemed mission critical and is regularly saved elsewhere.

`Warning` Cache data is not written to disk hence any data stored in the cache can be lost at any time. No guarantees given. 

## Document Data

### {type}:{id}

http://redis.io/topics/data-types#hashes

### recent:{type}

http://redis.io/topics/data-types#lists

## Statistics

### sys:db

http://redis.io/topics/data-types#hashes

### sys:cache

http://redis.io/topics/data-types#hashes