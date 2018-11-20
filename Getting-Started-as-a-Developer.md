Prerequisites:

* A Github account and Git ([Github has some really good instructions](https://help.github.com/articles/set-up-git))
* Ruby 2.2.0 or higher
* Bundler
* PostgresQL

Steps:

1. Fork this repository to your Github account.
2. Clone your fork to your machine.
3. `cd` into the directory you just cloned into.
4. Set up your databases in your Rails application:

        bundle exec rake db:setup

5. Run the tests to make sure they pass (If they don't, file a bug!):

        bundle exec rspec

6. The application requires an SSL certificate so to run the application, you will need to reference the sample certificates included in the repository. 

        rails s -b 'ssl://localhost:3000?key=[LOCATION ON YOUR MACHINE]/contextual-camoflage/.ssh/localhost.key&cert=[LOCATION ON YOUR MACHINE]/contextual-camoflage/.ssh/localhost.crt'

* sub [LOCATION ON YOUR MACHINE] with the location of where you cloned your repository. (example: /Users/martin/projects)

Access the local development site here: 

        https://localhost:3000

When you're ready to make a change:

1. Locate an [open Issue](https://github.com/ContextualCamouflage/contextual-camouflage/issues) and assign it to yourself. Please ask any questions around the feature/bug in the Issue itself. 
2. Make your changes and commit them. Please include tests!
3. Run the tests and make sure they pass.
4. Push your changes to your github fork: `git push origin fix-queries`. 
5. Send a pull request to the [main repository](https://github.com/ContextualCamouflage/contextual-camouflage).