# Data Structures  
**Introductory Tutorial**: [Data Types Intro](http://redis.io/topics/data-types-intro)  

All data structures have their own commands. Depending on the command used, redis decides which data structure to use.  
**Full command list:** [Command List](http://redis.io/commands)  
 
### Strings  
 _set / get_ commands. Ex: `set rsid_fares:1573880 '{"SeaterNAC":500, "SleeperNAC": 600, ...}'`. `get rsid_fares:1573880` should return the json value.  
**Related operations:**  
INCR - It parses the string as an integer, increments by one, and creates a new string.   
DECR, INCRBY, DECRBY - they internally use INCR.  
APPEND, GETRANGE etc.  
MSET - M stands for Multiple. So using MSET, we can set multiple keys together. Ex: `mset a 10 b 20 c 30`. This operation is atomic i.e; all the values are set at once.  
MSETNX - if you don't want to overwrite existing values.  
STRLEN [key] - Provides the length of the value (not the size of the internal representation).  

What will happen if we map a string key to an encoded image file & do a GETRANGE operation. Will it make sense?

**Encoding used for strings:**  "embstr", "int", "raw". Depending on the type of the value used, redis determines the encoding. When the key is reassigned, the encoding changes.  
* The "int" encoding is used to efficiently store integer values between LONG_MIN and LONG_MAX (as defined in your           environment's limits.h). This encoding takes up less space.  
*  Strings longer than 39 bytes are stored as "raw".  
*  strings shorter than 39 bytes are stored as "embstr".  
*  The size mentioned is defined as REDIS_ENCODING_EMBSTR_SIZE_LIMIT in redis.h.  

**Querying Encoding:** _object encoding key_name_ ([OBJECT command reference](http://redis.io/commands/OBJECT))  

 **Advanced Operations:** _SETBIT_ and _GETBIT_ commands. Example: [Spool](http://blog.getspool.com/2011/11/29/fast-easy-realtime-metrics-using-redis-bitmaps/).  

**Advanced Topics:** [Redis internal String Representation (Simple Dynamic String, SDS)](https://github.com/antirez/sds/blob/master/README.md)  

**Advantage of SDS:** Redis extensively uses strlen & append (data copy) operations. Those operations are O(N) operations. So to increase the performance of redis, number of operations needs to be minimized. SDS exactly does that. SDS also helps to create better locality of reference for efficient CPU caching. [See More Here](http://www.programering.com/a/MTOycTMwATg.html).

### Hash  
**Hash provides flexibility to represent an object in redis**. Rather than storing serialized form of data say JSON data against a key, we can create hash for a key and store values in different fields accordingly.  
Example: `hset rsid:123456 availability -20`. hset is used to create a hash with only one field. hget is used to retrieve the fields' data. Ex: `hget rsid:123456 availability`.  
But it is actually more practical to use hmset/hmget. These commands help to set & get multiple fields in a hash.  
Ex: `hmset rsid:12345 fare 1000.00 availability 20 city_pair_id 657 bus_type 'Volvo AC'`. So we can completely represent a route object using hash itself with hmset/hmget or hget command.  
**Format:** `hmset [key] field value [field1 value field2 value.......] , hmget [key] field [field1 field2 ...]`  

**Other hash commands:** HDEL [KEY] [FIELD], HKEYS [KEY], HGETALL [KEY], HINCRBY [KEY] VALUE,   
**Advantage**: The benefit would be the ability to pull and update/delete specific pieces of data, without having to get or write the entire value. 

**Encoding used for Hash:**  
* _Ziplist_ - ziplists store many elements in one sequential block of memory. Efficient for storing small sized data. Comes with lesser flexibility as memory blocks are directly manipulated. Traversal can't be in O(1) time because ziplist may store variable length of data (say integers / strings), so in order to retrieve any random element, you need to traverse the whole list from the head. But as ziplist is implemented in a compact memory space, such traversals practically seem fast (till a certain amount of element, bench marking can validate this claim). Ziplist provides better locality of reference with fast & efficient CPU caching due to its implementation.  
* _Linkedlist_ - behaves like a normal linked list with a heavy metadata overhead, but with a lot of flexibility for dynamic memory allocation.  
* _Quicklist_ - Linked list of zip lists. [Find more on Redis Quicklist](https://matt.sh/redis-quicklist-visions) 

What are the technical architecture of these 3 encodings? How are they represented in memory & can save space?  

[Interesting comparison between Linked List & Zip List](https://matt.sh/redis-quicklist)  

# Lists  
Ordered representation of elements.  
**Encoding:** ziplist, linkedlist.  
**Some Commands:** LPUSH [KEY] [ELEMENT], RPUSH [KEY] [ELEMENT], LRANGE [KEY] START END, LTRIM, RTRIM  
**Use Case:** Can be used to store logs, user actions, can be used as queue.   
**Other Features:** 
* In case of a list containing millions of elements, adding a new element in the head or in the tail of the list is still performed in constant time O(1).   
* Main feature of lists from the point of time complexity is the support for constant time insertion and deletion of (even many millions) elements near the head and tail. Accessing elements is very fast near the extremes of the list but is slow if you try accessing the middle of a very big list, as it is an O(N) operation.  
* Accessing an element by index is not so fast in lists implemented by linked lists (Arrays are better in this case)  
* With LRANGE, results can be easily paginated. (constant length in constant time).   
* Putting objects inside lists isn’t a good idea as you often need to access those objects and given that Redis is using Linked Lists as the underlying implementation, it’s not efficient.  
* Lists cann be sorted.

# Sets  
Un-ordered representation of unique objects.  
**Encoding:**   
**Use Case:** Storing unique rsids per journey date.  
**Some Commands:** SADD, SINTER, SISMEMBER, SUNION, SREM, SINTERSTORE.  
**Other Features:**  
* Sets are sortable.  
* Sets have a special encoding in /redis.config in just one case: when a set is composed of just strings that happens to be integers in radix 10 in the range of 64 bit signed integers. The following configuration setting sets the limit in the size of the set in order to use this special memory saving encoding.  
`set-max-intset-entries 512` 

# Sorted Sets  
Set with a score facility. The score provides sorting and ranking capabilities.  
**Encoding:**  
**Use Case:** Hot / trending routes. Most booked routes, companies, providers, journey dates. Can be used as priority queue.  
**Some Commands:** ZADD [KEY] SCORE ELEMENT ..., ZCOUNT [KEY], ZRANK / ZREVRANK [KEY] ELEMENT  
**Default Sorting:** low to high. ZREVRANK sorts high to low.  
**Other Features:**  
* ZSET is implemented via a dual-ported data structure containing both a skip list and a hash table, so every time you add an element Redis performs an O(log(N)) operation.    
* ZSets have a “default” ordering but you are still free to call the SORT command against sorted sets to get a different ordering (but in this case the server will waste CPU). Solution for having multiple orders is to add every element in multiple sorted sets simultaneously.    
* Calling again ZADD against an element already included in the sorted set will update its score (and position) in O(log(N)), so sorted sets are suitable even when there are tons of updates.  
*  ZSET is a equivalent of an Index in the SQL world.  

**Time Complexity in short:** [Redis Data Structures Time Complexity Visualization](https://redislabs.com/blog/red-is-beautiful-a-visualization-of-redis-commands#.V8vsrJh97IU)  

## OPTIMIZING MEMORY USAGE: USING THE ZIPLIST ENCODING
In order to ensure that these structures are only used when necessary to reduce memory, Redis includes six configuration options, shown in the following listing, for determining when the ziplist representation will be used for LISTs, HASHes, and ZSETs.  
Configuration options for the ziplist representation of different structures:  
`list-max-ziplist-entries 512`   
`list-max-ziplist-value 64`   
`hash-max-ziplist-entries 512`  
`hash-max-ziplist-value 64`  
`zset-max-ziplist-entries 128`  
`zset-max-ziplist-value 64`  

The basic configuration options for LISTs, HASHes, and ZSETs are all similar, composed of -max-ziplist-entries settings and -max-ziplist-value settings. Their semantics are essentially identical in all three cases. The entries settings tell us the maximum number of items that are allowed in the LIST, HASH, or ZSET for them to be encoded as a ziplist. The value settings tell us how large in bytes each individual entry can be. If either of these limits are exceeded, Redis will convert the LIST, HASH, or ZSET into the nonziplist structure (thus increasing memory).