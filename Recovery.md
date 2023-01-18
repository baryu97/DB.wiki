# Recovery

## struct log_t

```cpp
#pragma pack (push, 2)
struct log_header{
    uint32_t log_size;
    LSN_t LSN;
    LSN_t prev_LSN;
    int trx_id;
    int type;
};
#pragma pack(pop)

struct log_t{
    log_header header;
    char *log_data;

    char *get_byte();
    int64_t get_table_id();
    pagenum_t get_page_num();
    uint16_t get_offset();
    uint16_t get_data_length();
    char *get_before_img();
    char *get_after_img();
    LSN_t get_next_undo();
};
```

1. log_header
    
    log_header is common space of all type logs.
    
2. log_t 
    
    log_t has log_header and log_data field. log_data field is to store variable length data. log_t’s data can change according to before, after image size.
    

## Recovery process

1. Analysis pass
    
    Read all log asscending order. If find begin log, put it in loser table. If find commit or rollback log, delete it in loser table and put it in winner table.
    
2. Redo pass 
    
    In ARIES algorithm, recovery manager redo all log regardless winner or loser. Read log and get table id, page id, data length, offset, and after image. Get page data and check page LSN. If page LSN is bigger than log LSN(consider-redo case), recovery manager don’t need to write after image to page. Otherwise write after image to page.
    
3. Undo pass
    
    Recovery manager undo loser log. For all losers in loser table, push loser’s last log LSN(loser’s biggest LSN log) into priority queue(max heap). Pop one LSN and read that log. Then get table id, page id, data length, offset, and after image. Get page data and check page LSN. If page LSN is smaller than log LSN, recovery manager don’t need to undo process. Otherwise, write before image to page. After undo one log, push previous LSN of that log into priority queue until begin log(If type of that log is compansate, push next undo LSN instead of previous LSN) . When undo begin log, just append rollback log.