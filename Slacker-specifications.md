Slacker is based on [RSpec](https://github.com/rspec/rspec) - the de facto BDD framework for Ruby.  
As such, a Slacker specification is essentially an RSpec specification (with a twist - keep reading).

Slacker expects the specifications to be located in `spec` sub-folder of the [[Slacker project]].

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

## Slacker DSL


TO BE CONTINUED...