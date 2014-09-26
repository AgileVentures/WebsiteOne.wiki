## Step 1: Basic Project Setup

A great guide to starting off the project can be found [here](http://www.agileventures.org/articles/project-setup-new-users) (use https://github.com/AgileVentures/WebsiteOne as the project URL).

## Step 2: Run the setup script

Get the project dependencies by running these 2 commands in a bash shell terminal

    wget https://github.com/AgileVentures/setup-scripts/raw/develop/scripts/rails_setup.sh
    WITH_PHANTOMJS=true REQUIRED_RUBY=2.1.11  source rails_setup.sh

This script works best with Ubuntu 14.04 (Trusty Tahr) and Mac OS X 10.9 Mavericks, but please contribute installation instructions for other platforms.

## Step 3: Install the gems

    bundle install

## Step 4: Update the database

    bundle exec rake db:setup

## Step 5: Run the tests

    bundle exec rake spec
    bundle exec rake jasmine:ci
    xvfb-run bundle exec rake cucumber

Discuss any errors with the team.

## Step 6. Start the server

    bundle exec rails s

## Troubleshooting

You can find some solutions [on this page](https://github.com/AgileVentures/WebsiteOne/wiki/Development-environment-set-up)