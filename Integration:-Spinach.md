```ruby
class Spinach::FeatureSteps
  include FactoryBot::Syntax::Methods
end
```

## `FactoryBot::Syntax::Methods`

Including `FactoryBot::Syntax::Methods` gives you access to `build`, `build_list`, `create`, `create_list`, and `attributes_for` directly in your tests, such as:

```ruby
step "a user with 2 articles" do
  @user = create(:user, articles: build_list(:article, 2)) # not FactoryBot.create or FactoryBot.build_list
end
```