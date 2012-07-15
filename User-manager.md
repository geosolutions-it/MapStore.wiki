User Manager allows admin users to create and delete users. Only admin users can open the User Manager Window.

### Main window

![Main User Manager Window](http://dl.dropbox.com/u/645186/GeoSolutions/usermanager_window_annotated.png)

Functionalities:

* search user by name (sql like semantics);
* create a new user;
* list existing users;
* delete and existing user.

### Search by name

The input field in the top bar allows users to filter the user list by name.

### Add a new user

![Add User Window](http://dl.dropbox.com/u/645186/GeoSolutions/adduser_window.png)

Admin users can create a new user.

The meaning of form fields is:

* name: the user name;
* password: the password used by the user to log in;
* role: the role of the user (ADMIN or USER).

Form validation:

* fields cannot be blank;
* a role must be selected;
* user name must be unique.

