# Simple Lock table

# Struct and Global variable

```cpp
pthread_mutex_t lock_table_latch = PTHREAD_MUTEX_INITIALIZER;

std::unordered_map <str::pair<int64_t,int64_t>, hash_entry> hash_table;

struct lock_t {
  lock_t * prev;
  lock_t * next;
  hash_entry * sentinel;
  pthread_cond_t conditional_variable = PTHREAD_COND_INITIALIZER;
};

struct hash_entry{
    int64_t table_id;
    int64_t key;
    lock_t * tail;
    lock_t * head;
};
```

# Hashing

I use std::unordered_map <str::pair<int64_t,int64_t>, hash_entry>.

I referred to [https://stackoverflow.com/questions/17016175/c-unordered-map-using-a-custom-class-type-as-the-key](https://stackoverflow.com/questions/17016175/c-unordered-map-using-a-custom-class-type-as-the-key) to use pair as parameter of hash function. 

### Unordered_map

Unordered_map is dynamic hash table. When occur hash collision, unordered_map chains each element. Bucket size increases similar to extendible hashing. 

```cpp
unordered_map <int, int> hash_table;
int main(){
    int n = 100;
    int cur_bucket_size = hash_table.bucket_count();
    cout << hash_table.bucket_count() << endl;

    for (int i = 0; i < n; ++i) {
        hash_table.insert({i, i + 100}); 
        
        if (cur_bucket_size != hash_table.bucket_count()) {
            cout << hash_table.bucket_count() << endl;
            cur_bucket_size = hash_table.bucket_count();
        }
    }
}
```

Output : 

1  
13  
29  
59  
127  

# Function

```cpp
int init_lock_table();
lock_t* lock_acquire(int64_t table_id, int64_t key);
int lock_release(lock_t* lock_obj);
```

Except init_lock_table(), every function starts with pthread_mutex_lock() and end whth pthread_mutex_unlock().

1. lock_acquire() : Find hash_entry corresponding to table_id and key pair. There are 3 cases. 
    
    First, there is no corresponding hash_entry. In that case, make hash_entry and add lock_t to head of it. 
    
    Second, there is proper hash_entry. In that case, add lock_t to tail of hash_entry and sleep until lock_t becomes head of hash_entry.
    
    Third, there occur hash collision. In that case, return NULL.
    
2. lock_release() : Remove lock_t and make its next lock into head.