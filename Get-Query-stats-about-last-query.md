```python
// Execute a query
db.User.get(id=123)

// Get statistics
logger.debug("QUERY STATS:\nTook {stats.sum_time}, Executed {stats.db_count} time(s).".format(stats=db.local_stats[db.last_sql]))

```
https://docs.ponyorm.com/api_reference.html#QueryStat