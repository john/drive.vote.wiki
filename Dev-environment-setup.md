_Drive the Vote_ is a Rails 5 app, using: 
* a Postgres data store
* Sidekiq/redis for asynchronous jobs
* RSpec tests
* Haml/Sass templates & CSS
* Bootstrap JS/CSS framework

## System
1. Install RVM or your favorite ruby manager
1. `rvm install 2.2.5` or similar. Use 2.2.x for parity with production
1. Install homebrew: `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
1. `brew install gcc redis postgres`
  1. Follow homebrew instructions to auto-start redis and postgres at login.
1. Open `/etc/hosts` and add the line `127.0.0.1 local.drive.vote`

## App
1. Clone [drive.vote](https://github.com/john/drive.vote)
1. `cd drive.vote`
1. Set up a local .env file
1. Install bundler: `gem install bundler`
1. Bundle gems: `bundle install`
1. Set up local db:
  1. Create db user: `createuser -drs postgres` 
  1. `bundle exec rake db:create`
  1. `bundle exec rake db:migrate`
1. Run dev server: `rails s`

## To Send Emails in Local Dev
1. Add following to .env file:

  ```bash
  SEND_GRID_USER_NAME=XXX # Only required for sending emails
  SEND_GRID_PASSWORD=XXX # Only required for sending emails
  ```
1. In separate terminal, run Sidekiq: `bundle exec sidekiq`

## TODO:  
1. How to create a local user with admin privileges
1. Style guidelines
1. Policy for commits, PRs, code review, etc