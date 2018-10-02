We created a team email to own the heroku app.   

- Create an account on heroku.  
- brew install heroku in command line.
```
brew install heroku/brew/heroku
```
- Verify with
```
heroku --version
```
- Login to your heroku account
```
heroku login
Enter your Heroku credentials.
Email: example@example.com
Password (typing will be hidden):
Authentication successful.
```
Process now depends on whether you are the owner or a heroku collaborator.   
If owner  
```
heroku create
```
If collaborator get yourself added to the heroku app by the owner and then, in the local repo directory   
```
heroku git:remote -a damp-beyond-18538
```
You will need to sort out the databases too.
```
heroku run rake db:create
heroku run rake db:migrate
```

To deploy an updated app to heroku:  
Ensure you are on master branch and have pulled any merges  
Log in to heroku from CL as above  
Ensure your heroku remote is set up to the correct destination:  
```
heroku git:remote -a damp-beyond-18538
```
Run the migrations:
```
heroku run rake db:create
heroku run rake db:migrate
```
Then run:
```
git push heroku master
```
This pushes the master branch to your heroku remote.