When Slacker executes an example, every call to `query` and `sql` produces a SQL sub-script which is executed against the target database.  

Before Slacker runs this sub-script, however, it logs it in a SQL trace script file created separately for each example. This SQL trace script file accumulates SQL sub-scripts until the example completes or fails. Once the example is complete, depending on the outcome of the example, Slacker stores the SQL script in `debug/passed_examples` or `debug/failed_examples`.

A failed example's SQL trace script is the easiest way to troubleshoot a failing example.

Consider the following example:
```ruby
describe 'My Database' do
  it 'contains a user table when one is created' do
    # Use inline query to create the table
    query('create table MyTable(id int, name varchar(100));')

    # Now lookup the table by type and name using a more elaborate dynamic SQL template.
    # See template sql/sample_1/sysobject_with_params_2.sql.erb
    query_result = sql.sample_1.sysobjects_with_params_2(:xtype => 'U', :name => 'MyTable')
    query_result.count.should == 2
  end
end
```

The above example invokes the following template `sysobject_with_params_2.sql.erb`:
```erb
<%# Query sysobjects by a dynamic criteria depending on the presence of parameters %>
select * from sysobjects
  where 1 = 1
<%= options[:xtype].nil? ? '' : " and xtype = '#{options[:xtype]}'" %>
<%= options[:name].nil? ? '' : " and name = '#{options[:name]}'" %>;
```

The example creates a table, then queries SQL Server's schema for that object by name, but then incorrectly expects to see __two__ objects with that name. Excerpt from the example above:

```ruby
  ...
  query_result.count.should == 2
  ...
```

This will make the example fail.  
Executing `slacker` produces the following:

    1) My database contains a user table when one is created
       Failure/Error: query_result.count.should == 2
         expected: 2
              got: 1 (using ==)
       # ./spec/sample_1.rb:46:in `block (2 levels) in <top (required)>'