Backend:

models/user.py: This file gets the user input, based on the user being a coach or a student creates a different UI.
models/post.py: This file holds the functions coaches see when they want to create posts on the website.
security.py: This file makes sure user can safely log in.
validation.py: This files makes sure the user input is correct, warn them otherwise.
routes/auth.py: This file holds the functions for log in, log out, sign in, sign out.
routes/posts.py: This file holds and security checks coach recruiting posts.
routes/pages.py: This file holds the functions for the swimmers side of the website.
seed.py: This file contains, example data for testing. 

Templates:

auth/login.html: This file creates the frontend for the login page.
auth/register.html: This file creates the frontend for the registration page.
posts/list.html: This file creates the frontend for the recruiting posts page.
posts/detail.html: This file creates the frontend for the generating program information page.
posts/form.html: This file creates the frontend for editing or creating new posts page.
posts/_post_card.html: This file generates a preview card for a sports recruiting post
403.html: This file creates the 403 warning if someone else tries to edit a coach posts. 
base.html: This file serves as the base layout for the SwimMatch website
index.html: This file is showcasing the latest coach recruiting posts

Static:

static/css/main.css: This file creates the UI design.
static/js/main.js: This file creates interactive features to the website
