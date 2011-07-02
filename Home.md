<h1>Slacker</h1>
Slacker is an RSpec-based framework for developing automated tests for SQL Server programmable objects such as stored procedures and scalar/table functions.

```ruby
describe 'Sproc Get_Customer' do
  it 'works as expected' do
    # Preload test data
    load_csv('customter_data.csv', 'dbo.Customer')
    # Run Get_Customer and match results against expected results
    sql.get_customer(:name => 'John').should match('expected_results.csv')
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

