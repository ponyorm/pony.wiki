This pages lists some commonly used SQL stuff, and how that would work with pony.
Feel free to improve this list yourself!


### `LIMIT 50`
```python
.limit(50)
```
[Postgres Docs](https://www.postgresql.org/docs/8.3/static/queries-limit.html)

### `OFFSET 100`
```python
.limit(50, offset=100)
```
[Postgres Docs](https://www.postgresql.org/docs/8.3/static/queries-limit.html)

### Lowercase text column
```python
select(
  t in Tag if t.string.lower() == "TestText".lower()
)
```
