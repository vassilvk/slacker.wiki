<h1>Slacker</h1>
Slacker is a transacted RSpec-based framework for developing automated tests for SQL Server 2005 and 2008 programmable objects such as stored procedures, scalar/table functions, triggers, etc.

```ruby
describe 'Get_Top_Customers' do
  it 'ranks customers using the "Avg Weighted Days to Pay" ranking method' do
    # Preload test data
    load_csv('customter_seed_data.csv', 'dbo.Customer')
    # Run stored procedure Get_Top_Customers and match resultset against expected results
    sql.get_top_customers(:limit => 5).should match('expected_results.csv')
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
* [[Variable Interpolation]]

> [Slacker's Mailing List](https://groups.google.com/forum/#!forum/ruby_slacker)

