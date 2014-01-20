git push staging master
git push production master

heroku run rake db:migrate --remote staging
heroku run rake db:migrate --remote production
or 
heroku run rake db:migrate --app staging-speakerinnen-liste
heroku run rake db:migrate --app speakerinnen-liste

heroku run console --app staging-speakerinnen-liste
heroku run console --app speakerinnen-liste