Newline (enter) keypresses are actually stored automatically in the database.

The text form had to be modified to be %= form.text_area to accept newline characters rather than submitting on pressing return.

In order to display the newline characters (a single one is rendered as a 'br /' tag, two result in a < p > tag) the post output in the view had to be wrapped like so: simple_format(post.message)

Et voila!