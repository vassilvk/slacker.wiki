Sometimes we pass state between the example Ruby code and a SQL template/script in the form of values.
For example, if we had a local example variable "x" which is loaded by running a query, if we then wanted to run a select statement and fetch all the customers older than the value of "x", we would do something like this:
```ruby
x = query("select whatever from something")[0][:whatever]
y = query("select name from dbo.Customer where age > #{x}")[0][:name]
```