Given a User with many Articles:

```ruby
class User < ApplicationModel
  validate :name, presence: true
  has_many :articles
end

class Article < ApplicationModel
  validate :title, presence: true
  validate :body, presence: true
  belongs_to :user
end
```

We want to make User objects with some number of Articles:

```ruby
author_of_three = build(:user, with_articles: 3)
new_author = build(:user, with_articles: 0)
```

We can define these factory_bot definitions to accomplish this:

```ruby
FactoryBot.define do
  factory :user do
    name { "Zero Cool" }

    transient do
      with_articles { 0 }
    end

    articles do
      Array.new(with_articles) { association(:article) }
    end
  end

  factory :article do
    user
    title { "The Tyranny of Time" }
    body { "You should be napping more." }
  end
end
```