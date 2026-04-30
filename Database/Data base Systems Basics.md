---
tags:
aliases:
created: 2026-02-27 17:32:38
modified: 2026-03-02 18:54:58
visit-later: true
parent:
uid:
---
## Aspects to support
**Scale**: Keeping same performance as the size of data, queries and number of users goes up. Vertical scaling bigger machine, horizontal more machines
**Speed**: Performance - How fast the system completes CRUD operations
**Stability**: Consistent performance without crashes, memory leaks or performance degredation
**Evolution**: How easily a system can change over time without breaking (schema, version, indexes, features, scaling architecture)
**Reliability**:(Fault tolerance and recovery) avoid data loss and recover after failure (backups, replication and crash recovery)
**Cost efficiency**:Performance / availability per nit cost (hardware + cloud bills + licencing + operations / engineering time)
___
**Response time**: latency. Times it takes to complete one request
**Throughput**: Responses per unit time
**Concurrency**: How well the database handles **many simultaneous users/requests** without slowing down dramatically or causing errors (locks, contention, timeouts)

## Systems engineer
- Person who thinks about the data and it flows / is stored
	- How to model / evolve game data
	- When machine dies restore game state gracefully
## Case Study: Facebook
DB engineers greatly altered MySQL query engine for Facebook
## Case Study: Data management at X
Real challenge isn't tweet volume but **fan-out**. 
### First Approach
- A new tweet inserts the new tweet into a global collection of tweet. 
- When a user requests their home timeline, look up all people they follow (find tweets and merge them)
```sql
SELECT tweet.*, users.* FROM tweets
JOIN users ON tweets.sender_ID = users.id
JOIN follows ON follows.folowee_Id = users.id
WHERE follows.follower_Id = current_user;
```
### Second Approach
- Maintain a cache for each users home timeline
- When a user posts a tweet look up all people who follow the user and insert the new tweet into each of their home timeline caches
![[Obsidian_Management/attachments/Pasted image 20260228151636.png|500]]
### Hybrid Approach
- First approach for most users
- Users with a huge number of followers have their own queues that users timelines will access on demand

## Drawbacks of using file systems to store data
- Redundancy and inconsistency
- Special programs to access data
- Different data types different files
- Integrity constraints. Based into program code
- Atomicity of updates: data left in inconsistent state
- Concurrency can be uncontrolled which will lead to inconsistencies
- Security: Can't limit access via compartmentalisation. (Some data but not all the data)

## Database Architecture
- Centralised (Older-models):
	- One to a few cores, shared memory
- Client-Server(Modern):
	- One server machine executes work on behalf of multiple client machines
	- 2 tier, 3 tier, N-Tier architecture

### Tiers
- **1-tier (single-tier / standalone):** UI, application logic, and database all on the same machine (e.g., a local desktop app with an embedded DB like SQLite).
- **2-tier (client–server):** Client app talks **directly** to the database server (common in older desktop enterprise apps).
- **3-tier:** **Client (presentation)** → **Application server (business logic/API)** → **Database server (data)**. This is the most common for web/mobile apps.
- **N-tier (multi-tier):** A more expanded version of 3-tier (e.g., load balancer, multiple services/microservices, caching layer, messaging queue, analytics DB, etc.).


## SQL, sets and multisets
> Relational algebra only has set sbut SQL uses multisets

- `SELECT ...` → keeps duplicates (bag)
- `SELECT DISTINCT ...` → removes duplicates (set-like)
- `UNION ALL` → bag union (keeps duplicates)
- `UNION` (without ALL) → set union (removes duplicates)


## Relational Algebra


## SQL operations
Except
intercept
Exists
All
Any
Some
Union
Union All
With
### Cartesian-Product
Avoid as much as possible

## Join operations
Cartesian product with a filter


### Structure


## Database Engine
Three componenets
- Store manage
- Query processor
- Transaction management

## Not sure yet
- You never fully delete data. Create a separate logs data base to monitor deletes but never fully remove them.
- 


