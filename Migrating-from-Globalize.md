This an example process to migrate data from a Globalize-backed app to a Para-I18n one.

1. Code changes
2. Migrate data

## 1. Code changes

### Translations tables eager loading

Remove all the `includes(:translations)` and other associated calls that eager load and/or access directly the translations tables and models.

### `with_translations(locale)`

This helper does not exist, for now, and should be replaced in your code

### Friendly id 

Change all the `:globalize` module calls to `:i18n` in your models :

```ruby
friendly_id :title, use: [:slugged, :finders, :i18n]
```

### Missing table fields

Since `para-i18n` stores default_locale's translations directly in the tables fields, you need to create back all the fields that only existed in the translations table.

For example, if you translated a `'posts'` table `:title` and `:content` columns, you'll need to add back the `posts.title` and `posts.content` columns to your table :

```ruby
change_table :posts do |t|
  t.string :title
  t.text   :content
end
```

### Adding the `_translations:jsonb` column to your tables

Now, add the `_translations` column to all your needed models.


## 2. Migrate data

To use this script, just copy-paste it to a `lib/tasks/para_i18n_migration.rake`, and fill the `TRANSLATIONS_TABLES` array as described.

This script migrates your data and provides you with useful input to evaluate how much data has been moved. Once your data has been migrated, you can drop all the translations table in a migration.

> **Note** : It is recommended to start by pulling your production database, try the migration script locally and, if the result is satisfying, apply it to your production database. This script has proven to work on several production apps, but is just a simple snippet.

When configured, run the script with `rake para:i18n:migrate`.

```ruby
# Add your globalize translations table to the TRANSLATIONS_TABLES array, like the following.
#
# Tables that dont simply map to a model with their singular name must be specified at the end
# like shown below.
#
TRANSLATIONS_TABLES = -> {
  [
    '<table_1>_translations',
    '<table_2>_translations',
    '<some_table>_translations' => <ASpecificModelToUse>
    '<some_other_table>_translations' => <AnotherModelToUse>
  ]
}

class I18nMigrationCounters
  attr_reader :resources, :resources_by_model, :translations

  def initialize
    @resources = @translations = 0
    @resources_by_model = {}
  end

  def add(resource, translations)
    if (translations_count = translations.count) > 0
      @resources += 1
      @translations += translations_count

      @resources_by_model[resource.class.name] ||= 0
      @resources_by_model[resource.class.name] += 1
    end
  end
end

namespace :para do
  namespace :i18n do
    task migrate: :environment do
      counters = I18nMigrationCounters.new

      translations_tables_config = TRANSLATIONS_TABLES.call

      if Hash === translations_tables_config.last
        translations_tables = translations_tables_config[0..-2] + translations_tables_config.last.keys
        translated_models = translations_tables_config.last
      else
        translations_tables = translations_tables_config
        translated_models = {}
      end

      translations_tables.each do |translations_table_name|
        singular_table_name = translations_table_name.gsub(/_translations/, '')
        table_name = singular_table_name.pluralize

        model = translated_models[translations_table_name] || singular_table_name.camelize.constantize

        translated_columns = ActiveRecord::Base.connection.execute(
          "SELECT column_name FROM information_schema.columns WHERE table_name = '#{ translations_table_name }'"
        ).map do |h|
          colname = h['column_name']
          !colname.in?(['id', 'created_at', 'updated_at', 'locale']) ? colname : nil
        end.compact

        foreign_key = translated_columns.find { |col| col.match(/_id$/) }
        translated_columns.delete(foreign_key)

        model_name = table_name
        puts "model : #{ model.name } / foreign key : #{ foreign_key } / fields : #{ translated_columns.inspect }"

        model.find_each do |resource|
          translations = ActiveRecord::Base.connection.execute(
            "SELECT * FROM #{ translations_table_name } WHERE #{ foreign_key } = #{ resource.id }"
          )

          counters.add(resource, translations)

          translations.each do |translation|
            locale = translation['locale']

            if locale.to_sym == I18n.default_locale
              translated_columns.each do |column_name|
                resource.send(:"#{ column_name }=", translation[column_name])
              end
            else
              resource._translations ||= {}
              resource._translations[locale] ||= {}

              translated_columns.each do |column_name|
                resource._translations[locale][column_name] = translation[column_name]
              end

              if resource.class.respond_to?(:friendly_id_config)
                I18n.with_locale(locale) do
                  resource._translations[locale]['slug'] = nil
                  resource.set_slug
                end
              end
            end
          end

          resource._translations_will_change!
          resource.save(validate: false)
        end
      end

      puts "*************",
           "Migration complete : #{ counters.translations } translations updated for #{ counters.resources } resources !"

      counters.resources_by_model.each { |model, counter| puts "  ** #{ model } -> #{ counter } resources" }
      puts "*************"
    end
  end
end
```