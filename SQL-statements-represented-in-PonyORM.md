This pages lists some commonly used SQL stuff, and how that would work with pony.
Feel free to improve this list yourself!


### `DELETE`
##### by query
```python
delete(o for o in Order if o.status == 'CANCELLED')
```
[Pony Docs](https://docs.ponyorm.com/api_reference.html?highlight=delete#delete) 

##### with existing instance
```python
user = User.get(id=1234)
user.delete()
```
[Pony Docs](https://docs.ponyorm.com/api_reference.html#Entity.delete)

>##### NOT CONFIRMED WORKING:
>Or with an instance:
>```python
user = User.get(id=1234)
User.delete(user)
```


[Postgres Docs](https://www.postgresql.org/docs/8.3/static/sql-delete.html)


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

### `UNIQUE ("a", "b")`
```python
class Example(db.Entity):
    a = Required(str)
    b = Optional(int)
    composite_key(a, b)
```
[Pony Docs](https://docs.ponyorm.com/api_reference.html#composite-primary-and-secondary-keys)

### `lower(column)` Lowercase text column
```python
select(
  t in Tag if t.column.lower() == "TestText".lower()
)
```
[Postgres Docs](https://www.postgresql.org/docs/9.1/static/functions-string.html#FUNCTIONS-STRING-SQL)