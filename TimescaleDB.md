## See table chunks info using chunk_relation_size_pretty function
```sql
SELECT chunk_table, table_size, index_size, total_size FROM chunk_relation_size_pretty('meas_time_data');
```