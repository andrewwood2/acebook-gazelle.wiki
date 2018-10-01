We used the simple_hastag gem to implement hashtag functionality.  
https://github.com/ralovely/simple_hashtag  
 
The gem is very easy to use, through a few changes are needed as it has not been maintained for a few years and doesn't work out the box with Rails 5.  
 
In the file migrations files that are generated, add the rails version to the end of the class.
```
- class CreateSimpleHashtagHashtags < ActiveRecord::Migration
+ class CreateSimpleHashtagHashtags < ActiveRecord::Migration[5.1]
```
We also need to force an index name as the auto-generated names are too long for postgres. 
CreateSimpleHashtagHashtaggings:  
```
-      t.references :hashtag,      :index => true
-      t.references :hashtaggable, :polymorphic => true
+      t.references :hashtag,      :index => { :name => 'index_hashtaggings_hashtag' }
+      t.references :hashtaggable, :polymorphic => true, :index => { :name => 'index_hashtaggings_hashtaggable' }
```
CreateSimpleHashtagHashtags: 
```
-      t.string :name,             :index => true
+      t.string :name,             :index => { :name => 'index_hashtags_name' }
```
After that then the rails db:migrate should work.