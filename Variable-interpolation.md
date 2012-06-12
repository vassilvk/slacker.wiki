Sometimes we pass state between the example Ruby code and a SQL template/script in the form of values.
For example, if we had a local example variable "x" with value 36, if we wanted to run a select statement and fetch all the customers older than the value of "x", we would do something like this:
   ```ruby
   x = 36
   query "select name from dbo.Customer where age > #{x}"
