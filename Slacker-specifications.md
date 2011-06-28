A Slacker specification is a Ruby (*.rb) file located in folder `spec`.  
A specification contains one or more example groups defined using the `describe` method.  
Each example group contains one or more examples defined using the `it` method.

For example
```ruby
describe 'My Database' do
  it 'contains system tables' do
    # Example code goes here
  end
  
  it 'can play with numbers' do
    # Example code goes here
  end
end
```
