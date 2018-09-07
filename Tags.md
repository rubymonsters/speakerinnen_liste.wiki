We are using the gem 'acts-as-taggable-on' https://github.com/mbleigh/acts-as-taggable-on for our tags.

**Info:**
- users add tags themselves
- admins add the associated language to the tags
- admins assign tags to one or more than one `category`
- `user.topic_list` -> show all the tags a user has added
- we have at the moment more than 7.500 tags
- tags can `have_many` `categories`
- tags can `have_many` `locale_languages`
- we use the association to the `local_languages` to filter the tag clouds thought languages

```
ActsAsTaggableOn::Tag.class_eval do
  has_and_belongs_to_many :categories
  has_many :profiles
  has_many :tags_locale_languages
  has_many :locale_languages, through: :tags_locale_languages
```



**Profile:**

- all topics in the current locale and all topics without any language associated are shown in the profile show view ( profiles_controller.rb ) and profile index view ( profiles_helper.rb )

```
@topics = []
@topics << @profile.topics.with_language(I18n.locale)
@topics << @profile.topics.without_language
@topics = @topics.flatten.uniq
```

**Tagcloud:**
- in the tagcloud we only show 200 tags at once
- either just tags in the locale language scope or without language scope depending on the users settings

```
@tags_most_used_200 = 
if params[:all_lang]
  ActsAsTaggableOn::Tag.with_published_profile.most_used(200)
else
  ActsAsTaggableOn::Tag.with_published_profile.with_language(I18n.locale).most_used(200)
end
```

profile/show/index.html.erb:
```
<% if params[:category_id] %> <%# when in categories scope %>
 <%= render partial: 'profiles/tag' %>`
```

`<%= render partial: 'tag_cloud' unless params[:category_id] %>`




