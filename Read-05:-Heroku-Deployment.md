**Read**
[Heroku: Getting Started with Node](https://devcenter.heroku.com/articles/getting-started-with-nodejs)
  _Complete all of the steps through “View logs”_

1. With a (Heroku account)[https://signup.heroku.com/signup/dc] you can install the Heroku Command Line Interface (Node, npm and git are required for this to work) and once done login into your account through the command line.  2. To test clone from git the Heroku sample app.  
3. Then with the command `heroku create` you prepare a heroku to receive your app.  
4. This also creates a remote in your repo called heroku, using `git push heroku master` you will push your code to your heroku server.  
5. The command `heroku ps:scale web=1` will tell you that it is running.  
6. The command `heroku open` will open your app.  
7. The command `heroku logs --tail` will give you information on your app.

Done, my sample page is running here;
[https://vast-tor-34658.herokuapp.com/](https://vast-tor-34658.herokuapp.com/)

**Skim**
[Deploying a Simple Blog to Heroku](https://howtonode.org/deploy-blog-to-heroku)

