Changes to the databases are managed by the migration files.  
Don't change the schema; add a migration file.  
```
rails generate migration NAME [field[:type][:index] field[:type][:index]] [options]
```