## Setup on postgres

Change the gem from sqlite3 to pg in the Gemfile.  
In the config/database.yml file:  
 - Change the adapter from sqlite3 to postgresql  
 - Change the database names from db/name.sqlite3 to chosen_name and chosen_name_test  

Run rails db:setup

## Migrations

Changes to the databases are managed by the migration files.  
Don't change the schema; add a migration file.  
```
rails generate migration --help
```