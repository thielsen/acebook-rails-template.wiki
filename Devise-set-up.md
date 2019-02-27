_Note that these instructions only work if you have not yet created a User model or any databases._

Add the devise gem to your Gemfile:

```
gem 'devise'
```

Then in the command line run: 

```
bundle install
rails g devise:install
```

Open up the following file: `config/environments/development.rb` and add this line on line three: 
```
config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }
```

Update the following file: `app/views/layouts/application.html.erb` with the following code before the `yield` tag:

```
<% if notice %>
  <p class="alert alert-success"><%= notice %></p>
<% end %>
<% if alert %>
  <p class="alert alert-danger"><%= alert %></p>
<% end %>
```

In the command line run (user = scope/model)
```
rails g devise user
```

And then if you need to create your database run: `rails db:create` or else `rails db:migrate`.  Run `rails db:migrate RAILS_ENV=test` to create your test database.

To check everything works run your server http://localhost:3000/users/sign_up and create a user account and run RSpec to make sure your tests are passing.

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

In the command line run (user = scope/model):
```
rails generate devise:views users
rails generate devise:controllers users
```

Within the controllers methods will be commented out.  Leave the following lines as comments:
- `frozen_string_literal: true`;
- any GET / POST type statements that sit above the methods; and
- any descriptive sentences which sometimes explain how a method works.

In class Post include the statement: `belongs_to :users` 

In class User include the statement: `has_many :posts`

In `app/controller/application_controller.rb`, below the `protect_from_forgery` statement add `before_action :authenticate_user!` 

In `config/routes.rb` add a statement to define the root: `root to: 'posts#index'` (or whatever route applies)

Replace `devise_for :users` and add the following:
 
```
devise_for :users, controllers: {
       sessions: 'users/sessions'
     }
```

**How to configure custom form fields**

To configure custom form fields within sign in, open config/initializers/devise.rb and find `config.scoped_views`, set it to true and uncomment the line.  Update the migration file within db to include the following lines alongside the already generated lines for email and password.

```
t.string :first_name,         null: false, default: ""
t.string :last_name,          null: false, default: ""
```

Within the same file, after the already generated add_index lines, include:

```
add_index :users, :first_name, unique: false
add_index :users, :last_name, unique: false
```

Within views/users/registrations/new.html.erb add in the form fields:

```
  <div class="field">
    <%= f.label :first_name %><br />
    <%= f.text_field :first_name, autofocus: true %>
  </div>

  <div class="field">
    <%= f.label :last_name %><br />
    <%= f.text_field :last_name, autofocus: true %>
  </div>
```

**How to link your new form fields to the database**

The forms must be passed through the Devise parameter sanitizer. In ```application_controller.rb``` make sure you have the following:
```
before_action :configure_permitted_parameters, if: :devise_controller?
  before_action :authenticate_user!
  protected

  def configure_permitted_parameters
    devise_parameter_sanitizer.permit(:sign_up, keys: [:first_name, :last_name])
  end
```
