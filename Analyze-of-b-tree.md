# Analyze of b+tree

## Insertion

### Insertion process

1. Insertion start with calling `node * insert( node * root, int key, int value )`. If tree does not exist, it starts a new tree. If not, find leaf node and call `node * insert_into_leaf( node * leaf, int key, record * pointer )` when leaf can have one more key. Otherwise, call 

```cpp
node * insert_into_leaf_after_splitting(node * root, node * leaf, int key,
                                        record * pointer)
```

1. 1) insert_into_leaf just insert key and record into leaf.
    
    2) insert_into_leaf_after_splitting 
    
    2-1) make temp array to store keys and pointers.
    
    2-2) spilt node into two leaves 
    
    2-3) call 
    
    ```cpp
    node * insert_into_parent(node * root, node * leaf, int key,
                                            node * right)
    ```
    
    with new leaf and median value of keys.
    
2. insert_into_parent does similar things with insert. It can call 

```cpp
node * insert_into_node(node * root, node * n, int left_index, int key, node * right)

node * insert_into_node_after_splitting(node * root, node * old_node, int left_index,
																				int key, node * right)
```

according to the number of keys. 

1. 1) insert_into_node just insert key into internal node.
    
    2) insert_into_node_after_splitting 
    
    2-1) make temp array to store keys and pointers.
    
    2-2) spilt node into two nodes 
    
    2-3) call 
    
    ```cpp
    node * insert_into_parent(node * root, node * leaf, int key,
                                            node * right)
    ```
    
    with new new and median value of keys. 
    

## Deletion

### Deletion process

1. Deletion starts with calling `node * db_delete( node * root, int key )`. It find record and leaf node with certain key. And it call `node * delete_entry( node * root, node * n, int key, void * pointer )`.
2. 1) delete_entry call `node * remove_entry_from_node(node * n, int key, node * pointer)` . 
    
    2) After removing key and pointer, delete_entry does different actions according to case.
    
    2-1) Case 1 : delete from root. 
    
    delete_entry call `node * adjust_root(node * root)`
    
    2-2) Case 2 : node’s num_keys is more than min_keys.
    
    terminate function
    
    2-3) Case 3 : node’s num_keys is less than min_keys.
    
    call `int get_neighbor_index( node * n )` and calculate neighbor pointer, key index and key which between node and neighbor.
    
    Case 3-1 : node and neighbor has few keys.
    
    call 
    
    ```cpp
    node * coalesce_nodes(node * root, node * n, node * neighbor,
                          int neighbor_index, int k_prime)
    ```
    
    Case 3-2 : node and neighbor has many keys.
    
    call 
    
    ```cpp
    node * redistribute_nodes(node * root, node * n, node * neighbor,
                              int neighbor_index,
                              int k_prime_index, int k_prime)
    ```
    

## Sturct modification

### Split

Split occur when node’s number of keys is full. In given code, there are two split function (insert_into_leaf_after_splitting, insert_into_node_after_splitting). They do a similar role. 

1. When we have to insert into a full node, make temp array and store keys. 
2. Calculate split index. After that, divide and store keys into given node and new node. (new node’s keys are always bigger than given node’s one.) The median key of temp array (i.e. k_prime ) is equal to new node’s first key in case of splitting leaf. In case of splitting internal node median key does not belong to both given node and new node. 
3. Call insert_into_parent with new node and median key. If parent node is full, repeat this process.

### Merge

Merge occur when node’s number of keys is less than minimun number of keys and neighbor has few keys. (Deletion process Case 3-1 ) This process starts with calling coalesce_nodes. 

1. Find neighbor node and parent key between neighbor and given node.
2. Give all key of given node to neighbor node. In case of internal node, give parent key which find in stage 1 to neighbor node.
3. Call delete_entry with parent key to delete that key. If parent’s number of key is less than minimun number of keys and neighbor has few keys, repeat this process.

## Simple design of on-disk B+ tree

```cpp
struct page_header{
  pagenum_t parent_num;
  unsigned short is_leaf;
  unsigned short num_keys;
  char reserved[128 - 16 - 16];
  uint64_t free_space = 3968;
  pagenum_t page_pointer;
}

struct leaf_page {
  struct page_header header;
  char page_body[4096 - sizeof(page_header)];
}

struct entry{
  int64_t key;
  pagenum_t page_num;
}

struct internal_page {
  struct page_header header;
  struct entry[248];
}
```

There are some difference between on-disk and on-memory B+ tree. First, All node should be based on page. Second, page size is fixed at 4096byte. So order is fixed at 249. 

First problem is simple. Just use page based struct and use page number instead of pointer. But second one is dificult. That means all node size is fixed at 4096byte. So it is difficult to use variable size array in page based node. However, size of value is variable. So in my design, leaf_page have fixed space (i.e. page_body) to maintain page size. When we need to use data in that space, make on-memory variable size array from that space. (Using memcpy function.)  Modify on-memory array. And then write data from on-memory array to fixed space.