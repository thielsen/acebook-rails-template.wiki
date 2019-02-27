Add gemfile with devise gem

```
gem 'devise'
bundle install
```

Run in the command line:
```
rails g devise:install
```

Update the following file: `config/environments/development.rb` and add this line: `config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }` on line three.

Update the following file: `app/views/layouts/application.html.erb`
With the following ruby html before the `yield` tag:
```
<% if notice %>
  <p class="alert alert-success"><%= notice %></p>
<% end %>
<% if alert %>
  <p class="alert alert-danger"><%= alert %></p>
<% end %>
```

run `rails g devise user` (user or other scope/model in the command line.  Followed by `rails db:create` if you need to create your database, else `rails db:migrate`.  Also run `rails db:migrate RAILS_ENV=test` to create your test database.
Run Rspec to make sure it works and run your server http://localhost:3000/users/sign_up and create a user account.

Add a nav bar as follows to the `app/views/layouts/application.html.erb`  file before the prior `if notice` statement:

```
<p class="navbar-text pull-right">
   <% if user_signed_in? %>
     Logged in as <strong><%= current_user.email %></strong>.
     <%= link_to 'Edit profile', edit_user_registration_path, :class => 'navbar-link' %> |
     <%= link_to "Logout", destroy_user_session_path, method: :delete, :class => 'navbar-link'  %>
   <% else %>
     <%= link_to "Sign up", new_user_registration_path, :class => 'navbar-link'  %> |
     <%= link_to "Login", new_user_session_path, :class => 'navbar-link'  %>
   <% end %>
   </p>
```

In class Post include the statement: `belongs_to :users` 
In class User include the statement: `has_many :posts`
