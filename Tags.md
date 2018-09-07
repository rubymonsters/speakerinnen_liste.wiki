We are using the gem 'acts-as-taggable-on' https://github.com/mbleigh/acts-as-taggable-on for our tags.

**Info:**
- users add tags themselves
- `user.topic_list` -> show all the tags a user has added
- we have at the moment more than 7.500 tags
- tags can `have_many` `categories`
- admins assign tags to one or more than one `categories`
- tags can `have_many` `locale_languages`
- we use the association to the `local_languages` to filter the tag clouds thought languages

**Profile:**

- all topics in the current locale and all topics without any language associated are shown in the profile show view ( profiles_controller.rb ) and profile index view ( profiles_helper.rb )

```
  @topics = []
    @topics << @profile.topics.with_language(I18n.locale)
    @topics << @profile.topics.without_language
    @topics = @topics.flatten.uniq
```

**Tagcloud:**


```
@tags_most_used_200 = if params[:all_lang]
                            ActsAsTaggableOn::Tag.with_published_profile.most_used(200)
                          else
                        ActsAsTaggableOn::Tag.with_published_profile.with_language(I18n.locale).most_used(200)
                          end
```






```
ActsAsTaggableOn::Tag.class_eval do
  has_and_belongs_to_many :categories
  has_many :profiles
  has_many :tags_locale_languages
  has_many :tag_languages #looks like this is not longer used, can we delete it?
  has_many :locale_languages, through: :tags_locale_languages
```