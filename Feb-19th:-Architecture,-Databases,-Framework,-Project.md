### Some Handy Data Structures
 - Don't use hashmap: use ConcurrentHashmap
 - volatile to ensure processor keeps variable in register

### Architecture
 - size: users, load, data amount
 - simplicity: abstraction of complex parts of code to simplify coding
 - How is code laid out? What are we doing?
 - ex. Client-Server: client sends requests, server responds
 - ex. Given a user's cart, recommend other items \<I\>
    - if item in cart, do not recommend
    - if cart \<I\> can form a meal with I<sub>N+1</sub>, recommend

**Upstream** -> [S1] -> [S2] => S2 is upstream from S1

**Requirements/Constraints**
 - Latency: (maybe using a database is not the best idea - spreadsheet instead?)
    - What is acceptable latency error? - Based on Season, Region, Day of Week, Time of Day
    - How do we calculate latency? - Moving Average
 - Security: Usually a business requirement; Rate Limiting per user; Encryption/Hashing of sensitive user data
 - Geography

**CAP Theorem** 
Consistency ~ read after write 
Availability 
Partition Tolerance 

**Pipe and Filter**
 - Data pipeline (dataflow, airflow, scio, luigi)
 - in -> [ ] -> [ ] -> [ ] -> out

**Event-Based Architecture**
 - Publish/Subscribe (Pub/Sub)
 - Publish something to a **Topic** and have **Subscribers**

### Databases
 - Organized collection of Data
 - Relational Database: A collection of tables and schemas structures according to the relational model (RM) which represents data as tuples grouped into relations
 - Stores data for access
 - Persistent (disk) storage
 - Concurrent (TCP/HTTP) 

(see notes for more info)