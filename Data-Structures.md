# Data Structures  
**Introductory Tutorial**: [Data Types Intro](http://redis.io/topics/data-types-intro)  

All data structures have their own commands. Depending on the command used, redis decides which data structure to use.  
**Full command list:** [Command List](http://redis.io/commands)  
### Strings  
 _set / get_ commands. Ex: set rsid_fares:1573880 '{"SeaterNAC":500, "SleeperNAC": 600, ...}'. get rsid_fares:1573880 should return the json value.  
Related operations: INCR, DECR, INCRBY, DECRBY, APPEND, GETRANGE, MSET etc.  
MSET - M stands for Multiple. So using MSET, we can set multiple keys together. Ex: _mset a 10 b 20 c 30_. This operation is atomic i.e; all the values are set at once.  
MSETNX - if you don't want to overwrite existing values.  
STRLEN [key] - Provides the length of the value (not the size of the internal representation).  

What will happen if we map a string key to an encoded image file & do a GETRANGE operation. Will it make sense?

**Encoding used for strings:**  "embstr", "int". Depending on the type of the value used, redis determines the encoding. When the key is reassigned, the encoding changes.  

**Querying Encoding:** _object encoding key_name_ ([OBJECT command reference](http://redis.io/commands/OBJECT))  

 Advanced Operations: SETBIT and GETBIT commands. Example: [Spool](http://blog.getspool.com/2011/11/29/fast-easy-realtime-metrics-using-redis-bitmaps/)  

### Hash  
**Hash provides flexibility to represent an object in redis**. Rather than storing serialized form of data say JSON data against a key, we can create hash for a key and store values in different fields accordingly.  
Example: _hset rsid:123456 availability -20_. hset is used to create a hash with only one field. hget is used to retrieve the fields' data. Ex: _hget rsid:123456 availability_.  
But it is actually more practical to use hmset/hmget. These commands help to set & get multiple fields in a hash.  
Ex: _hmset rsid:12345 fare 1000.00 availability 20 city_pair_id 657 bus_type 'Volvo AC'_. So we can completely represent a route object using hash itself with hmset/hmget or hget command.  
**Format:** _hmset [key] field value [field1 value field2 value.......] , hmget [key] field [field1 field2 ...]_  

**Other hash commands:** HDEL [KEY] [FIELD], HKEYS [KEY], HGETALL [KEY]  
**Advantage**: The benefit would be the ability to pull and update/delete specific pieces of data, without having to get or write the entire value. 

**Encoding used for Hash:** ziplist, quicklist, linkedlist  

What are the technical architecture of these 3 encodings? How are they represented in memory & can save space?  

[Interesting comparison between Linked List & Zip List](https://matt.sh/redis-quicklist)  

# Lists  
Ordered representation of elements.  
**Encoding:** ziplist, linkedlist.  
**Some Commands:** LPUSH [KEY] [ELEMENT], RPUSH [KEY] [ELEMENT], LRANGE [KEY] START END, LTRIM, RTRIM  
**Use Case:** Can be used to store logs, user actions, can be used as queue.  

# Sets  
Un-ordered representation of unique objects.  
**Encoding:**   
**Use Case:** Storing unique rsids per journey date.  
**Some Commands:** SADD, SINTER, SISMEMBER, SUNION, SREM, SINTERSTORE.  

# Sorted Sets  
Set with a score facility. The score provides sorting and ranking capabilities.  
**Encoding:**  
**Use Case:** Hot / trending routes. Most booked routes, companies, providers, journey dates.  
**Some Commands:** ZADD [KEY] SCORE ELEMENT ..., ZCOUNT [KEY], ZRANK / ZREVRANK [KEY] ELEMENT  
**Default Sorting:** low to high. ZREVRANK sorts high to low.

**USING THE ZIPLIST ENCODING**
In order to ensure that these structures are only used when necessary to reduce memory, Redis includes six configuration options, shown in the following listing, for determining when the ziplist representation will be used for LISTs, HASHes, and ZSETs.  
Configuration options for the ziplist representation of different structures
* list-max-ziplist-entries 512
* list-max-ziplist-value 64
* hash-max-ziplist-entries 512
* hash-max-ziplist-value 64
* zset-max-ziplist-entries 128
* zset-max-ziplist-value 64  

The basic configuration options for LISTs, HASHes, and ZSETs are all similar, composed of -max-ziplist-entries settings and -max-ziplist-value settings. Their semantics are essentially identical in all three cases. The entries settings tell us the maximum number of items that are allowed in the LIST, HASH, or ZSET for them to be encoded as a ziplist. The value settings tell us how large in bytes each individual entry can be. If either of these limits are exceeded, Redis will convert the LIST, HASH, or ZSET into the nonziplist structure (thus increasing memory). 