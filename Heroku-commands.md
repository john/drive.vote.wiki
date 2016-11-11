### Deploying
`heroku ps:scale web=1` (to solve: http://blog.anthonyringoet.be/heroku-no-web-processes-running/)
### Database
`heroku pg:reset DATABASE` <-- be careful, destructive  
`heroku run rake db:migrate`  
`heroku run rake db:seed`  
`git push heroku master && heroku run rake db:migrate && heroku restart`


### Env variables
`heroku config`  
`heroku config:get REDISCLOUD_URL`  
`heroku config:set GITHUB_USERNAME=joesmith`  

`heroku run rails console`

https://github.com/nemrow/rails_app_cheatsheet/blob/master/heroku.rdoc