The website and the database is deployed to Heroku.  
Heroku Redis service used as the broker for Django Q clusters.  
Heroku Postgres service used for database deployment  
The database service supports up to 10,000,000 rows and 10GB storage and maximum 20 connections.  

Heroku Procfile configuration is shared below:  
2 dynos are used. One for the web processes, the other for the worker processes.  
web: waitress-serve --channel-timeout=3000 --port=$PORT [application_name].wsgi:application   
worker: python manage.py qcluster  