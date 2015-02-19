# Devise  
   Ludus uses [Devise](https://github.com/plataformatec/devise) for its user system. Devise handles all user registration, login, authentication, and sessions.
It allows for quick user-oriented navigation throughout the app. In it's basic form, Devise creates a user database that stores an email, password, and creation/update timestamps. This also allows for the tracking of all messages on Ludus, as they all belong to a user.

https://github.com/plataformatec/devise

#What's in This Deployment
The purpose of this deployment was to modify the databases, processes, and views to change the output of a users email when displaying a message to the user's first and last name. To do this two columns were added, "first_name" & "last_name" to a generated migration that was then raked to modify the database. All views were updated so that would require signing up/editing to output the first and last name fields. I then updated the message list to display first and last names instead of email addresses by changing the variable on the show document.

To get everything to function properly, I had to generate my own RegistrationsController to sanitize the new parameters. After writing those, I had to change the Devise routing in the routes.rb folder to override the previous route to allow my new sanitization to commence.