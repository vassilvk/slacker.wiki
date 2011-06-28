Slacker is based on [RSpec](https://github.com/rspec/rspec) - the de facto BDD framework for Ruby.  
As such, a Slacker specification is essentially an RSpec specification.

What follows is a brief introduction to the basics of the RSpec specification DSL. For those of you who are familiar with RSpec, you can jump straight to section [[Slacker DSL]].

An RSpec (Slacker) specification is a Ruby (*.rb) file located in folder `spec` within the project folder.

A specification contains one or more example groups defined using the `describe` method.  
Each example group contains one or more examples defined using the `it` method.

For example:
```ruby
# Example group
describe 'My Database' do
  # First example
  it 'contains system tables' do
    # Example code goes here
  end
  
  # Second example
  it 'can play with numbers' do
    # Example code goes here
  end
  ...
end
```
