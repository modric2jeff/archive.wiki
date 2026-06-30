```
DO $$
DECLARE
    rows_deleted INT;
BEGIN
    LOOP
        -- Delete in chunks of 10,000 using the internal physical row identifier (ctid)
        WITH batch AS (
            SELECT ctid FROM my_large_table 
            WHERE created_at < '2025-01-01' -- Your deletion condition
            LIMIT 10000
        )
        DELETE FROM my_large_table 
        WHERE ctid IN (SELECT ctid FROM batch);
        
        GET DIAGNOSTICS rows_deleted = ROW_COUNT;
        
        -- Exit the loop when there are no more matching rows to delete
        EXIT WHEN rows_deleted = 0;
        
        -- Optional: Sleep for a brief moment to let other production queries execute
        PERFORM pg_sleep(0.1); 
    END LOOP;
END $$;


```


https://www.cnblogs.com/hxlasky/p/19049039