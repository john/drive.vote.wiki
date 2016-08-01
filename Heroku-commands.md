### Database
`heroku pg:reset DATABASE` <-- be careful, destructive  
`heroku run rake db:migrate`  

### Env variables
`heroku config`  
`heroku config:get REDISCLOUD_URL`  
`heroku config:set GITHUB_USERNAME=joesmith`  

`heroku run console`

https://github.com/nemrow/rails_app_cheatsheet/blob/master/heroku.rdoc