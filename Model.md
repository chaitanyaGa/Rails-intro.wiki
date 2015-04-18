What is Model?

`rails g model Article`

Now Add columns to your Model

Naming Conventions

*Database Table - Plural with underscores separating words (e.g. blog_authors).

*Model Class - Singular with the first letter of each word capitalized (e.g. BlogAuthor).

*Foreign Key - Follow the pattern singularized_table_name_id (e.g blog_author_id)



Databases: sqlite3, Postgresql, oracle, acses, mysql, mongodb...............on and on

OMG!!

So many databases..

But what if the client comes in and says that he wants to move the database to MySQL or maybe Postgres. What then ??

**Migrations** to rescue:

Migrations are a convenient way to alter your database schema over time in a consistent and easy way. They use a Ruby DSL so that you don't have to write SQL by hand, allowing your schema and changes to be database independent.


```
class CreateArticle < ActiveRecord::Migration  
  def change  
    create_table :articles do |t|  
      t.string :title  
      t.text :description  
      t.timestamps null: false  
    end  
  end  
end
```

`rails generate migration AddAuthorToArticles`

If the migration name is of the form "AddXXXToYYY" or "RemoveXXXFromYYY" and is followed by a list of column names and types then a migration containing the appropriate add_column and remove_column statements will be created.

Running migrations 

Changing existing migrations

Reversing migrations

**Associations**

    belongs_to
    has_one
    has_many
    has_many :through
    has_one :through
    has_and_belongs_to_many
