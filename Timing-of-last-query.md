```python
# Execute a query
db.User.get(id=123)

# Get statistics
stats = db.local_stats[db.last_sql]

# Print it
logger.debug(
    "QUERY STATS:\nTook {sum_time} second(s), Executed {db_count} time(s).".format(
       sum_time=stats.sum_tine, db_count=stats.db_count
    )
)

```
`db.last_sql` returns last SQL query.    
`db.local_stats` returns a dictionary of [`QueryStat`](https://docs.ponyorm.com/api_reference.html#QueryStat) Objects, the keys are the SQL queries.
> ```
> QUERY STATS:
> Took 1.4071071147918701 second(s), Executed 2 time(s).
> ```

As one-liner this would be equivalent:
```python
logger.debug("QUERY STATS:\nTook {s.sum_time}, Executed {s.db_count} time(s).".format(s=db.local_stats[db.last_sql]))
```