## Make it simple to extend Definition

## Null objects for options

```ruby 
# extend Definition
class Definition
  builder :default, -> (value) { Uber::Options::Value.new(value) or Null }, 
    null: true
```

`Definition#[]` returns `Null` if nothing set.
