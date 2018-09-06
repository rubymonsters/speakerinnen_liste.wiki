We are using the gem 'acts-as-taggable-on' https://github.com/mbleigh/acts-as-taggable-on for our tags.

- users add tags themselves
- we have at the moment more than 7.500 tags
- tags can `have_many` `categories`
- admins assign tags to one or more than one `categories`
- tags can `have_many` `locale_languages`
- we use the association to the `local_languages` to filter the tag clouds thought languages


```
ActsAsTaggableOn::Tag.class_eval do
  has_and_belongs_to_many :categories
  has_many :profiles
  has_many :tags_locale_languages
  has_many :tag_languages #looks like this is not longer used, can we delete it?
  has_many :locale_languages, through: :tags_locale_languages
```