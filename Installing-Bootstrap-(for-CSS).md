Bootstrap makes CSS easier than writing the damn thing from scratch.

To install Bootstrap on this Rails project:

The following are required in your ```Gemfile```
```
gem 'bootstrap'
gem 'jquery-rails'
```
Then:
* Rename app/assets/stylesheets/application.css to application.scss.
* Open the file and remove all the ```*= require```, and ```*= require_tree``` statements.
* Insert ```@import "bootstrap";``` in the file on its own line.

Open ```app/assets/javascripts/application.js```. Update it so that the require section at the bottom of the file includes the following:
```
//= require jquery3
//= require popper
//= require bootstrap
//= require_tree .
```
When you run your server, it will have basic styling provided by Bootstrap. This can then be edited.

**Styling with Bootstrap**
https://hackernoon.com/using-bootstrap-in-rails-5-969cbe423926

If you are using an external theme (or parts of an external theme) make sure you copy all required JS files to ```app/assets/javascripts/```

(With thanks to https://medium.freecodecamp.org/add-bootstrap-to-your-ruby-on-rails-project-8d76d70d0e3b)


