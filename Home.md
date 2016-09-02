# Introduction (A bit theory)  
   Redis is a data structure server, simply not just a key value store. It provides several data structures like - String, List, Set, Sorted Set & the most important one - hash. Redis almost stores every thing in memory. It provides capabilities like - db replication (master slave architecture), transnational capabilities (pipe-lining), persistance to disk (snapshot & AOF), support for atomic operation, almost all operations in O(1) virtually.  

# Installing Redis
How to install redis in Ubuntu?  
1. [Download Latest Stable Redis](http://redis.io/download)  
2. Extract the file to a directory called: redis at a suitable location.  
3. cd redis  
4. make  
5. make test  
6. sudo make install  
7. cd utils  
8. sudo ./install_server.sh (This will enable redis as a background demon).  
9. Use **sudo service redis_6379 start, sudo service redis_6379** stop to stop the redis service. 6379 is the default port for redis. OR: issue: **/usr/local/bin/redis-server /path/to/redis.conf** to start redis at a particular port.  
10. To set Redis to automatically start at boot, run: **sudo update-rc.d redis_6379 defaults**  
11. Issue the following command to enter into redis cli:  
**redis-cli -h 127.0.0.1 -p 6379**    **[Format: redis-cli -h host_address -p port_number**] 

_Redis cli is the command line utility through you can input readable text data and play with redis data structures._  

# Important Directories & Locations  
1. Redis dump location: _/var/lib/redis/6379(port)/dump.rdb (when SAVE / BGSAVE enabled)_  
2. Configuration Location: _/etc/redis/redis_6379.conf_  
3. Redis server binary location: _/usr/local/bin/redis-server_  
4. Redis cli binary location: _/usr/local/bin/redis-cli_  
5. PID Location: _/var/run/redis_6379.pid_  
6. Log Location: _/var/log/redis_6379.log_  

# Understanding Redis Configuration File (Administration)  
1. _bind 127.0.0.1 ::1_ - bind is very important. It secures redis by exposing redis to a specific network interface. bind 127.0.0.1 means that redis will only respond when requesting client share the interface 127.0.0.1 (client running on the same machine). If no bind is explicitly specified in conf, redis will only listen to IPv4 and IPv6 loopback addresses 127.0.0.1 and ::1, and from Unix domain sockets. In public domain, to listen to multiple specific interface, redis can be configured as below:  
_bind 192.168.1.100 10.0.0.1_  
2. port 6379 - Specifies the port, if port = 0, redis will not listen to any TCP port.  
3. save 900 1 - save to disk after 900 sec (15 min) if at least 1 key changed, similarly save 300 10, save 60 10000 are default options. They can be set according to the application need. When save happens, it blocks redis temporarily to accept client connection.  
4. BGSAVE - creates a parallel process to save data in the background when the criterias match.  
5. requirepass foobared - needed for security.  
6. maxclients 10000 - after 10000 clients, redis will throw this error: 'max number of clients reached'  
7. maxmemory [bytes] 
8. **MAXMEMORY POLICY** -  
_volatile-lru_ -> remove the key with an expire set using an LRU algorithm.  
_allkeys-lru_ -> remove any key according to the LRU algorithm.  
_volatile-random_ -> remove a random key with an expire set.  
_allkeys-random_ -> remove a random key, any key.  
_volatile-ttl_ -> remove the key with the nearest expire time (minor TTL).  
_noeviction_ -> don't expire at all, just return an error on write operations.  
With any of the above policies, Redis will return an error on write operations, when there are no suitable keys for eviction.  
9. maxmemory-samples amount [default 5] ... - redis will pick the specified amount of keys and remove the least recently used among them.   
10. 2 kind of disk persistance - SAVE/BGSAVE or Append only. Append only can be configured with these 3 options: "no", "everysec", "always".no: don't fsync, just let the OS flush the data when it wants. Faster. always: fsync after every write to the append only log. Slow, Safest. everysec: fsync only one time every second. Compromise.
GOTCHA! - For Appendonly mode - Lot of Disk I/O when written always for huge transactions, can get redis stalled too. But less chance of loosing huge data. For SAVE/BGSAVE mode, a lot of data can be lost from the last saving time.  
11. In redis database is identified by its id. Default database id is 0. For switching to a different database say to switch to database 1, type select 1 in the cli. 

# Important Characteristics  
1. Max size of Key / value is 512 MB.  
2. Any binary object like png, jpeg images can be used as keys. Serialized / Encoded objects can be used as keys.  
3. Key / values are stored as byte arrays for faster retrieval of data & faster network sharing.  
4. Redis represents of data structures are different from our data structures, so they can consume more memory / cpu but can provide high speed.  
5. For redis, keys are everything and values are nothing. Redis doesn't care about values (in most cases). So basically values can be anything. Redis doesn’t allow you to query an object’s values. So the flexibility of querying in relational database world is going to be missed in redis. 
6. Redis doesn't provide auto compression of data as it saves everything in byte array.  
7. How fast redis is depends on what kind of keys being used? Mostly we will be using small strings as keys. So we can expect a fast redis environment.  
8. In relational db, we try to minimize the number of queries, db calls. But as redis is non relational db, we might have to make a redundant system and communicate with redis multiple times. But that should be pretty insignificant as redis is very fast. 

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











