##Getting Started#
Ensure that you've installed all the dependencies necessary for basic Ruby on Rails development. See http://installrails.com for more info. After you've installed all the necessary software, install [GitHub for Windows](https://windows.github.com) in order to access the source code. Once you've installed the software and logged into your GitHub account, clone the `infant-passport` repository to your local machine. 

You will also need to install the [Heroku toolbelt](https://toolbelt.heroku.com/windows) in order to interact with the production and staging servers. Once you've done this, open the command line and `cd` into the directory where you've cloned the app. Run the command `heroku git:remote -a production-infant-passport`. This allows you to push to the production webserver -- however, do not push there unless the group has decided to push out a new release of the app! Should you wish to test the app in a production environment, push to the Heroku staging remote (to be added).

##Source Control#
Before you begin working on the application, ensure you have the most up-to-date version of the codebase by running `git pull origin master` from the command line. If you are only making minor changes or bug fixes you can make changes on the main branch. However, any feature additions or major alterations should be done on a separate branch -- run `git checkout -b my-branch` in order to create a new branch. 

Once you've made all the necessary changes, run `git commit -a -m "Commit message"` to commit your changes to your local repository. Ensure that your commit message is sufficiently descriptive that the other team members are able to understand what you did. Then run `git checkout master` to switch back to the master branch, followed by `git merge my-branch` in order to merge your changes back into the main branch. Finally, run `git push origin master` to push your changes back to the GitHub repository. 

##Editing the Code#
###First Steps#
After cloning the code to your local machine for the first time, it is necessary to install all the required Ruby gems for development. Open the command line, `cd` into the app directory and run `bundle install` to download the relevant dependencies.

