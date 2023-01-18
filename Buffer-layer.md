# Buffer layer

# Struct and Global variable

```cpp
struct Buffer {
    page_t frame;
    int64_t table_id;
    pagenum_t page_num;
    bool is_dirty = false;
    bool is_pinned = false;
    Buffer *next;
    Buffer *prev;
};

Buffer * head = nullptr;
int max_size;
int cur_size = 0;
```

# Design

### Circular doubly linked list

Each buffer frame is node and it points next, previous node. Tail’s next node is head and head’s prev node is tail. Head is most recently used one and tail is victim of LRU policy (if it is not pinned).

Advantage : It is easy to rearrange according to LRU policy. It is easy to find victim of LRU policy (find it from tail).

Disadvantage : Search operation’s time complexity is O(n). 

# Function

```cpp
int buffer_init(int num_buf); //set max buffer size

pagenum_t buffer_alloc_page(int64_t table_id); //allocate page using buffer

void buffer_free_page(int64_t table_id, pagenum_t pagenum); //free page using buffer

void buffer_read_page(int64_t table_id, pagenum_t pagenum,
                    struct page_t *dest, bool pin); //read page using buffer

void buffer_write_page(int64_t table_id, pagenum_t pagenum,
                     const struct page_t *src); //write page using buffer

Buffer * buffer_find(int64_t table_id, pagenum_t pagenum); //find certain page in buffer

Buffer * buffer_register(int64_t table_id, pagenum_t pagenum); //add or substitute page in buffer

int shutdown_buffer(); //free buffer and write page to disk
```

# Function details

1. buffer_find() : Search buffer. If find correct page return that buffer node. Otherwise return nullptr.
2. buffer_register() : If buffer can have more page, registe one page and make it tail. Otherwise find victim page from tail and substitute it new page. 
3. buffer_read_page() : If there isn’t specific page in buffer, call buffer_register(). Read page and store it into buffer. 
4. buffer_write_page() : If there isn’t specific page in buffer, call buffer_register(). Write it into buffer and unpin it and turn on dirty bit.
5. buffer_alloc_page() : Call file_alloc_page() to allocate page. Function file_alloc_page() change header page information. So if buffer have header page, read header page after call file_alloc_page().
6. buffer_free_page() : Call file_free_page() to free page. If buffer have certain page, unpin it and clean dirty bit. Function file_free_page() change header page information. So if buffer have header page, read header page after call file_free_page().
7. shutdown_buffer() : Free all buffer node. If buffer’s dirty bit is true, write page into disk.