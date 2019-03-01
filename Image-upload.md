## To allow posting pictures to our app, we used 'paperclip' along with 'imagemagick'

<i>For Rails 5.2.0 on, check out this [active storage tutorial](https://www.youtube.com/watch?v=fVtGy3QL9xg)</i>

Add to the Gemfile:
```
  gem "paperclip", "~> 6.0.0"
```

Run `bundle install` and `brew install imagemagick`<br>

Go to **'config/environments'** and add the following two lines before the end line in both documents **'development.rb'** and **'production.rb'**.
```
   Paperclip.options[:image_magick_path] = "/opt/ImageMagick/bin"
   Paperclip.options[:command_path] = "/opt/ImageMagick/bin"
```

In **'models/post.rb'** add the following lines in the class:
```
  has_attached_file :image, styles: { medium: "300x400#", thumb: "100x100>" }
  validates_attachment_content_type :image, content_type: /\Aimage\/.*\z/
```
<i>customise size and name of the :image to :picture or :avatar, etc if appropriate</i>

Run `rails generate paperclip post image`. In **'db/migrate'** you will notice a new file.<br>

Go to **'views/post'** and edit the form as first line below to included _multipart: true_ and add the file_field :image
```
<%= form_for @post, html: {multipart: true} do |form| %>
  <%= form.label :message %>
  <%= form.text_field :message %>
  <%= form.file_field :image %>
  <%= form.submit "Submit" %>
<% end %>
```

<i>In this case, the devise gem does not require an explicit html form below. If you do have it, make sure to add a _file_field :image, id :image_, copying a _text_field :message_ you already have.</i>

Go to **'controllers/posts_controller.rb'** and edit the params in the method 'create' to include the image params:
```
Post.create(user_id: current_user.id, message: params[:post][:message], image: params[:post][:image])
```
_or in the post_params method (if applies)_
```
params.require(:post).permit(:title, :description, :image)
```
Run `rake db:migrate`
<i>if you get an error, you might be able to fix it replacing the class name of your db:migrate file, as suggested by the error. The run `rake db:migrate` again.</i>

In **'views/posts/index.html.erb'** (or show.html.erb) add code to show the image:
```
<p><%= image_tag(post.image.url, style:'width:50%') %></p>
```
<i>Customize size as needed.</i><br>
If you do not want to force the existence of a picture in your post, you can hide the 'Missing' message with an if case:
```
  <% if post.image.url != '/images/original/missing.png' %>
    <p><%= image_tag(post.image.url, style:'width:50%') %></p>
  <% end %>
```
<i>in this case '/images/original/missing.png' was the url for a missing image, however you can check what applies to you by outputting it to the browser first
```
  <%= post.image.url %>
```

#### Restart the server and try it!

Resources:<br>
<a href="https://github.com/ImageMagick/ImageMagick"> - ImageMagick Github</a><br>
<a href="https://www.youtube.com/watch?v=9BJY-4VNCvs"> - Paperclip YT tutorial</a><br>
<a href="https://github.com/thoughtbot/paperclip"> - Paperclip Github</a><br>