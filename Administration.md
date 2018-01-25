## Accessing Admin 

your-website-on-heroku/admin

## Logging In

When deploying Contextual Camouflage for the first time, run: 

`$ heroku run rake db:seed`

This will create a login for you. Login to the application and create a new user using the confidential credentials that you would like you to use to access the site. 

**Important: delete the seed user so no one can anonymously access the site.**

## Features Available

CC is implemented using RailsAdmin. Admins can: 

* Easily query the database
* Implement custom filters for running advanced queries
* Export records to Excel/CSV
* Add new records from the dashboard
* Edit/Delete records (including new Installations and Users)

