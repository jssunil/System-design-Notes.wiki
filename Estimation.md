Back of the envelope Estimation

Estimates of common performance number to get a good feel of designs
You are doing approximation
Power of two - till 15


![image](https://user-images.githubusercontent.com/5330006/153797480-3bd7d394-a933-41e8-bb6a-a6b296d4e991.png)

What are common latency numbers?
Example: https://colin-scott.github.io/personal_website/research/interactive_latency.html

        L1 Cache - 0.5 ns
        L2 Cache - 7 ns
        L3 Cache - 25 ns
        1K bytes 1 Gbps network - 10 microseconds
        Read 1 MB data sequentially from memory - 250 microseconds



1ns = 10-9 secs
1 microsec = 10 -6 secs
1 millisecond = 10 -3 secs
1000 ms = 1 second
1 ms = 10 -3 seconds = 1000 microseconds = 1000000 ns


  How do we measure performances?
        Mean
        Median
        Percentiles (most commonly used)


Disk is slow (has physical moving hardware)
SSD is faster than Disk (as it does not have physical moving hardware)
Memory is faster than SSD
L3 Cache is faster than RAM
L2 faster than L3
L1 Cache is fastest

Should consider network latency
Round Trip on a datacenter
Simple Compression and decompression: 1KB takes 2000 microsecs
Encryption: The average time for encrypting/decrypting 3mb file is about 1.5 sec

Read one db page: DB page size is 16K. For in-memory DB, it is faster.
IT depends on query, and indexes on the data.
B+ trees have constant read time.
Writing to DB will have overhead of write-ahead logs + transactions overhead.
If RDBMS is horizontally partitioned then distributed transactions (2PC) will be overhead.

What is throughput? - The number of messages successfully transmitted per unit time. Controlled by available bandwidth, signal to noise ratio and hardware limitations. Bandwidth is the potential measurement. Throughput is the actual measurement.

http://highscalability.com/numbers-everyone-should-know

    What is SLI (not SLA)? With example
    What is SLO? Example
    What is SLA? with Example



http://highscalability.com/blog/2011/1/26/google-pro-tip-use-back-of-the-envelope-calculations-to-choo.html


Example:

18K connections per day. How many per second?

18000/86400 ~= 20000/100000 = 0.2 (approx)

1 mill = 10 6
1 bill = 109
1 trill = 1012

Storage capacity
1 B = 8 bits
1KB = 1024 B
1 mB = 

k * k = m
m * k = g

Ref: https://www.youtube.com/watch?v=VBw703pjC3E

Memorising the transactions 

https://dev.to/ievolved/how-i-calculate-capacity-for-systems-design-3477

One million transactions per day is:
~42k per hour
~700 per minute
~12 per second

How to do capacity estimation
Find read/write ratio
Number of transactions
How much data transfer
Network bandwidth
Number of requests a server has to serve
Number of servers needed.
How a LB can handle these number of requests

How much data does YOUTUBE store daily

https://www.youtube.com/watch?v=0myM0k1mjZw

Number of users:  1B
Users upload videos 1B / 1000 * 10 mins = 107 mins = 30 TB per day
Average video size

2 Hrs = 0.4 GB = 400 mb for 2 hours
200 mb per hour
3 MB per min

107 mins * 3 MB = 30 TB per day
Fault tolerance + replication = 90 TB
Different resolutions: HD, 720P, 480P, 144P = 2X storage (Twice)
So 180 TB. ~= 0.2 PB per day

Estimate cache metadata for each video
Thumbnail, title, desc
Thumbnail: 1MB / 100 = 10KB
10KB * (Popular videos) = 90 days

10KB * 90 * 1M = 1 TB RAM

1 TB / 16 GB = 64 nodes in Cache system
Redundancy = 64 * 3 * 2 ~= 500 nodes (16 GB RAM)

Number of processor required to process videos in a day
1 million videos a day
10 mins each (Avg)

107 mins a day

1000 *  104 = 104/ 3 GB per sec = 400 MB per second. Raw footage processing

Process = Read + Process + Write

Now processing is 400 MB per seconds

Read 10 ms + processing +  20 ms (Write)

10 + 20 + 20 = 50 ms to process 1 MB of data

400 MB of data = 400 * 50 * 10-3 sec / sec = 20 sec / sec = 20 processors * 2 = 40 processors
