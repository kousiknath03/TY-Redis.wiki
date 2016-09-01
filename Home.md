# Introduction (A bit theory)  
   Redis is a data structure server, simply not just a key value store. It provides several data structures like - String, List, Set, Sorted Set & the most important one - hash. Redis almost stores every thing in memory. It provides capabilities like - db replication (master slave architecture), transnational capabilities (pipe-lining), data synchronization to disk (snapshot & AOF), support for atomic operation, almost all operations in O(1) virtually.  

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
9. Use **sudo service redis_6379 start, sudo service redis_6379** stop to stop the redis service. 6379 is the default port for redis.  
10. To set Redis to automatically start at boot, run: **sudo update-rc.d redis_6379 defaults**  
11. Issue the following command to enter into redis cli:  
**redis-cli -h 127.0.0.1 -p 6379**    **[Format: redis-cli -h host_address -p port_number**] 

_Redis cli is the command line utility through you can input readable text data and play with redis data structures._ 
