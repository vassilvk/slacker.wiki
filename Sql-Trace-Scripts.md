When Slacker executes an example, every call to `query` and `sql` produces a SQL sub-script which is executed against the target database.  

Before Slacker runs this sub-script, however, it logs it in a SQL trace script file created separately for each example. This SQL trace script file accumulates SQL sub-scripts until the example completes or fails. Once the example is complete, depending on the outcome of the example, Slacker stores the SQL script in `debug/passed_examples` or `debug/failed_examples`.

A failed example's SQL trace script is the easiest way to troubleshoot a failing example.