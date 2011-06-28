Slacker is based on [RSpec](https://github.com/rspec/rspec) - the de facto BDD framework for Ruby.  
As such, a Slacker specification is essentially an RSpec specification (with a twist - keep reading).

Slacker expects the specifications to be located in the `spec` sub-folder of the [[Slacker project]].

A specification contains one or more example groups defined using the `describe` method. Each example group contains one or more examples defined using the `it` method.

For example:
```ruby
# spec/my_nifty_sproc_spec.rb

# Example group
describe 'my_nifty_sproc' do
  # First example
  it 'does miracles with numbers' do
    # Example code goes here
  end
  
  # Second example
  it 'puts some system sprocs to shame' do
    # Example code goes here
  end
  ...
end
```

If you are not familiar with the basic RSpec specification structure, please [read here](http://relishapp.com/rspec/rspec-core/v/2-5/dir/example-groups/basic-structure-describe-it).

## Slacker Execution

When you execute `slacker`, it launches RSpec, bootstraps it with the Slacker environment and then executes the specifications.  

The Slacker environment delivers <a href="#slacker_dsl">Slacker DSL</a> to your specifications. It also  maintains the connection to the target database, the evaluation and execution of your [[SQL Templates]] as well as logging the T-SQL generated for each example.

Slacker executes each example in a separate T-SQL transaction which is rolled back after the example is complete.  
This ensures that every example starts with a clean slate database. It also means that you do not need to clean up your test database after every execution of Slacker -- all changes performed by an example are automatically rolled back at the end of the example.

## <a name="slacker_dsl">Slacker DSL</a>
Slacker DLS is a collection of database-aware and Slacker project specific methods available to your specification code.

* <a href="#query">query</a>
* <a href="#sql">sql</a>
* <a href="#csv">csv</a>
* <a href="#load_csv">load_csv</a>
* <a href="#touch_csv">touch_csv</a>
* <a href="#match">match</a>

### <a name="query">query</a>
Use `query` to execute a T-SQL script of one or more statements against the target database.  

```ruby
describe 'My database' do
  it 'contains system objects' do
    result = query "select name from sysobjects where xtype = 'S';"
  end
end
```

TO BE CONTINUED...