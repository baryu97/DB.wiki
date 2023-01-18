# Implementation of on-disk b+tree

# Used Struct

```cpp
struct page_header {
    pagenum_t parent_num;
    int is_leaf;
    int num_keys = 0;
    char reserved[128 - 16 - 16];
    uint64_t free_space = 3968;
    pagenum_t page_pointer;
};

struct leaf_page {
    struct page_header header;
    char page_body[4096 - sizeof(page_header)];
};

struct entry {
    int64_t key;
    pagenum_t page_num;
};

struct internal_page {
    struct page_header header;
    struct entry entrys[248];
};

#pragma pack (push, 2)
struct slot {
    int64_t key;
    uint16_t size;
    uint16_t offset;
};
#pragma pack(pop)

struct leaf_and_data {
    struct leaf_page *page;
    struct slot *keys;
    char **values;

    leaf_and_data() {
        page = (leaf_page *) malloc(PAGE_SIZE);
    }

    ~leaf_and_data() {
        free(page);
    }
};
```

Internal page and leaf page have similar page header. So I use same page header. Internal page don’t use free space and use page_pointer to point leftmost page. Leaf page use it to point right sibling page. 

Struct leaf_and_data is cluster of slots and values and page. It is difficult to use raw data in leaf page body. So I use leaf_and_data. Read data from page and store it in keys and values. Before I write page in disk, write data keys and values into page body.

# Util function

```cpp
bool find_key(int64_t table_id, int64_t key);

pagenum_t make_node_page(int64_t table_id);

pagenum_t make_leaf_page(int64_t table_id);

pagenum_t find_leaf(int64_t table_id, int64_t key);

int read_page_body(struct leaf_and_data &leaf_node);

int read_page_body(struct leaf_and_data &leaf_node, int n);

int write_page_body(struct leaf_and_data &leaf_node);
```

1. find_key() : If db has key return true, otherwise return false.
2. make_node_page() : Allocate page and make it node and return that pagenum.
3. make_leaf_page() : Allocate page and make it leaf and return that pagenum. 
4. find_leaf() : Find leaf page may have given key and return that pagenum.
5. read_page_body() : Read data from leaf page body and store. It allocate (number of keys + n) size array for Insertion.
6. write_page_body() : Write data to page body and free memory.

# Sturct leaf_and_data details

```cpp
#pragma pack (push, 2)
struct slot {
    int64_t key;
    uint16_t size;
    uint16_t offset;
};
#pragma pack(pop)

struct leaf_and_data {
    struct leaf_page *page;
    struct slot *keys;
    char **values;

    leaf_and_data() {
        page = (leaf_page *) malloc(PAGE_SIZE);
    }

    ~leaf_and_data() {
        free(page);
    }
};

int read_page_body(struct leaf_and_data &leaf_node);

int read_page_body(struct leaf_and_data &leaf_node, int n);

int write_page_body(struct leaf_and_data &leaf_node);
```

To handle variable leagth values, I use leaf_and_data. 

1. read_page_body() : Allocate slot array and char * array (number of keys + n) size and read slot data from page body using memcpy(). And allocate char array (i.e. values[i]) according to value size (i.e key[i].size). Read value data from page body using memcpy() and value offset(i.e. values[i].offset).
2. write_page_body() : Calculate value offset. The value of first slot locates end of page. Other one locates front of previous one. After calculating offset, write data to page body and free memory.

Thanks to write_page_body(), I don’t care about value offset when occur deletion or insertion.

# Insertion

```cpp
int db_insert(int64_t table_id, int64_t key, const char *value,
              uint16_t val_size);

pagenum_t insert_into_parent(int64_t table_id, pagenum_t left, int64_t key, pagenum_t right);

pagenum_t insert_into_leaf_after_splitting(int64_t table_id, pagenum_t leaf_offset,
                                           int64_t key, const char *value, uint16_t val_size);

pagenum_t insert_into_internal_after_splitting(int64_t table_id, pagenum_t old_page_offset,
                                               int left_index, int64_t key, pagenum_t right_offset);
```

1. db_insert() : Insert key into leaf page when leaf has enough space. Otherwise call insert_into_leaf_after_splitting().
2. insert_into_parent() : Insert key and new page offset when there is enough space. Otherwise call insert_into_internal_after_splitting().
3. insert_into_leaf_after_splitting() : Make new leaf page and shift half larger keys. And call insert_into_parent() with new leaf page offset and new leaf page’s smallest key.
4. insert_into_leaf_after_splitting() : Make new internal page and shift half larger keys. And call insert_into_parent() with new internal page offset and new internal page’s smallest key. 

# Deletion

```cpp
int db_delete(int64_t table_id, int64_t key);

pagenum_t delete_entry(int64_t table_id, pagenum_t n_offset, int deletion_index);

pagenum_t coalesce_nodes(int64_t table_id, pagenum_t n_offset, pagenum_t neighbor_offset, int neighbor_index);

pagenum_t redistribute_nodes(int64_t table_id, pagenum_t n_offset, pagenum_t neighbor_offset, int neighbor_index);
```

1. db_delete() : Delete leaf page’s key. If leaf has enough data, just delete. Otherwise according to neighbor page’s free space perform coalesce or redistribute. When occur coalescing, call delete_entry().
2. delete_entry() : Delete internal page’s entry. If internal page has enough number of keys, just delete. Otherwise according to neighbor page’s number of keys call coalesce_nodes() or redistribute_nodes().
3. coalesce_nodes() : Coalesce internal pages. And call delete_entry().
4. redistribute_nodes() : Redistribute internal pages and change parent key.