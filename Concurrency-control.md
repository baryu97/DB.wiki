# Concurrency control

## Lock mode

1. Shared
    
    Shared lock can work with other shared lock at the same time. db_find() require shared lock. I'll call it S in this document.
    
2. Exclusive
    
    Exclusive lock only can work alone. db_update() require exclusive lock. I'll call it X in this document.
    

## Deadlock detection

I use driected graph to express waiting situation. When specific lock have to sleep because of other locks, add driected edge. 

### Deadlock detection process

Deadlock situation occur when I add lock in lock table. 

1. Add lock in lock table. 
2. Find what it have to wait for its turn to come. There can be many things that meet the conditions. (ex. S→S→S→X)
3. Check whether cycle exists or not. 
4. If it exists, abort the lock’s transaction. 

## Abort and rollback process

I use unordered_map(hash map) to store information for rollback.(Because I will use only find and insert operation on that structure.) Information for rollback only needs initial value. So if hash map already has information of specific key, we don’t need to update rollback information. 

After successfully detect deadlock situation, rollback process must proceed. Rollback process is very similar to commit process. Find rollback information in hash map, rewrite to database and release lock. Repeat that for all lock of the transaction.

## Wake up special situation

When lock release, it have to wake up other lock which have to sleep because of it. Most situation just wake up immediately following lock, but there are some special case.

1. X→S→S→S… Problem
    
    All S behind X are sleeping because of X, so when X release, they should be wake up. In this case X should wake up all lock until another X comes.
    
2. T1(S)→T2(S)→T2(X) Problem
    
    T2(X) is sleeping because of  T1(S). So T1(S) should wake it up. But in this case T2(X) isn’t T1(S)’s  immediately following lock. So I check immediately following lock and following lock of following lock.
    

## Implicit locking

Implicit locking is locking without lock table. Just update value without lock and note transaction id on data slot. In explicit locking, lock table prevent conflict. But in implicit locking, page latch will prevent conflict. 

### The order of holding latch in implicit locking

1. acquire lock table latch (to prevent insert lock after check the lock table)
2. acquire buffer manager latch (to prevent LRU order)
3. acquire page latch (to prevent page value and to prevent conflict)
4. release buffer manager latch
5. release page latch
6. release lock table latch

## Lock compression

Lock compression is to express many record id at once by using bits. 

Transaction only needs to have up to three locks per page. Shared lock, Exclusive lock, Temporary lock. Temporary lock is used to represent sleeping lock. When temporary lock wake up, it is absorbed into shared or exclusive lock. Because one transaction can have only one sleeping lock, one transaction only needs to have up to three locks. 

## Reference

Cycle detection algorithms : [https://kesakiyo.tistory.com/15](https://kesakiyo.tistory.com/15)

## Final code submission date

Last commit before Dec 7, 2022 11:59pm GMT+900