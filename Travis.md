Implementing Travis was easier than expected. Simply sign up to Travis with your Github account and then activate it for the repos you want.  
For Travis to work it needs a .travis.yml file with some basic config. After specifying language ruby, most of the default configurations work fine for the tools we use.   
Databases:  
The trickiest part was getting Travis to setup a database so that the tests could use the models we'd created. You need to tell it which database type you're using (PostgreSQL in our case) under the services header. Then you need a command to actually create the test database. You need to give this database the same name as the test database in the repo.   
In the end it ends up looking like this:  
```
language: ruby
services:
  - postgresql
before_script:
  - psql -c 'create database pgapp_test;' -U postgres
```