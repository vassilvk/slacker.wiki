Sometimes we pass state between the example Ruby code and a SQL template/script in the form of values.
For example, if we had a local example variable "x" which is loaded by running a query, if we then wanted to run a select statement and fetch all the customers older than the value of "x", we would do something like this:
```ruby
x = query("select top 1 x from dbo.Whatever")[0][:x]
y = query("select name from dbo.Customer where age > #{x}")[0][:name]
```

This will work perfectly well, but will generate a hard-coded debug trace SQL file which will look like this:
```sql
select top 1 x from dbo.Whatever
select name from dbo.Customer where age > 36
```