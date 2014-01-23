### Initial set up - Getting started
   * Log in to your GitHub account at ```http://github.com```
   * Got to ```https://github.com/AgileVentures/WebsiteOne``` and click the **Fork** button up in the left corner. That will fork the repo to your GitHub account.
   * Open your terminal and navigate to the folder where you want to store the WebsiteOne project.
   * Clone the project from your GitHub account to your local machine using ```git clone https://github.com/YOUR_GITHUB_USERNAME/WebsiteOne```
   * Remember that the current codebase is the **develop** branch. Use ```git checkout develop``` 
   * Run ```bundle install```
   * Run ```rake db:migrate```
   * Fire up the rails server with ```rails s```
   * Open your browser and navigate to: ```localhost:3000```
   * **If everything is okay with your set up, you should now see the WebsiteOne site in your browser.**

### Installation script

If you are on a Linux system you can execute a script that makes sure that you have all the necessary software installed on your system. The script also clones the WebsiteOne project and runs all the steps needed to set up the development enviroment for you.

See the following [install script](https://gist.github.com/apelade/8203553) 

### Installation issues (TBD)

* PostgreSQL
* Ubuntu
* Mac
* Capybara-webkit
* Heroku deployment