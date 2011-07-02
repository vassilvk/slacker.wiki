<h1>Slacker</h1>
Slacker is an RSpec-based framework for developing automated tests for SQL Server programmable objects such as stored procedures and scalar/table functions.

```ruby
describe 'Stored procedure Get_Top_Customers' do
  it 'works as expected' do
    # Preload test data
    load_csv('customter_seed_data.csv', 'dbo.Customer')
    # Run stored procedure Get_Top_Customers and match result against expected result
    sql.get_top_customers(:count => 5).should match('expected_result.csv')
  end
end
```

* [[Installation]]
* [[Quick Start]]
* [[Slacker Project]]
* [[Running Slacker]]
* [[Slacker Tests]]
* [[Helper Modules]]
* [[SQL Trace Scripts]]

> [Slacker's Mailing List](https://groups.google.com/forum/#!forum/ruby_slacker)

