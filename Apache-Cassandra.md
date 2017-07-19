Welcome to the DataBase_Architecture wiki!

I would say the writes in Cassandra are More efficient then reads.
Cassandra writes all the incoming data into a memory table structure called Memtable. From Memtable it is flushed into disc the structure in disc is called as SSTable.
Both Memtable and SSTable belong to a ColumnFamily as when you write data you will be writing data belonging to a column family.

Note that there will be only 1 Active Memtable in memory per column family , there can be multiple SSTables in disc until compaction happens.

Reads in Cassandra happens through Memtable if the Value is present in Memory else it will read though ALL SSTables and give you the latest value. When i say read through all SSTables , it does scan all the SSTables it has a Bloom Filter which acts as an Index
http://www.ebaytechblog.com/2012/07/16/cassandra-data-modeling-best-practices-part-1/
http://www.datastax.com/dev/blog/the-most-important-thing-to-know-in-cassandra-data-modeling-the-primary-key
http://martin-ouellet.blogspot.in/2015/01/cassandra-data-modelling.html
https://opencredo.com/spring-data-cassandra-overview/
http://docs.datastax.com/en/archived/cassandra/1.1/docs/#about-ordered-partitioners
http://myjourneyonjava.blogspot.in/2015/08/restful-api-using-spring-boot-and.html
http://docs.spring.io/spring-data/cassandra/docs/1.1.0.M1/reference/htmlsingle/
http://docs.spring.io/spring-data/cassandra/docs/current/reference/html/
https://github.com/relops/cqlc/blob/master/cqlc/cqlc_test.go#L298
https://github.com/spring-projects/spring-data-cassandra/blob/master/spring-data-cassandra/src/main/java/org/springframework/data/cassandra/core/CassandraTemplate.java


Cassandra Performance Tuning
https://www.packtpub.com/mapt/book/big_data_and_business_intelligence/9781849515122/4/ch04lvl1sec63/saving-memory-on-64-bit-architectures-with-compressed-pointers

https://community.hortonworks.com/questions/31827/what-to-do-for-performance-tuning-of-cassandra-dat.html


Net Flix Architecture
https://medium.com/netflix-techblog/introducing-dynomite-making-non-distributed-databases-distributed-c7bce3d89404

Casendra polling
http://docs.datastax.com/en/developer/java-driver/2.0/features/pooling/

http://www.beyondthelines.net/databases/the-cassandra-java-driver/

https://stackoverflow.com/questions/27667228/async-writes-seem-to-be-broken-in-cassandra
