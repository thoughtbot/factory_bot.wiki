```ruby
class Minitest::Spec
  include FactoryBot::Syntax::Methods
end
```

## `FactoryBot::Syntax::Methods`

Including `FactoryBot::Syntax::Methods` gives you access to `build`, `build_list`, `create`, `create_list`, and `attributes_for` directly in your tests, such as:

```ruby
it "renders itself" do
  user = create(:user, articles: build_list(:article, 2)) # not FactoryBot.create or FactoryBot.build_list
  writer = build(:writer) # not FactoryBot.build
  
  user.render(writer)

  _(writer.to_s).must_equal "User with two articles"
end
```