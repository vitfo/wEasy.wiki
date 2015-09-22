## Login

In this wiki page you find out information about wEasy authentication and autorization.

#### Authentication

When the user fills login form and submits it, following method from **BasicAutorizationAndAuthenticationSession.java** is called:

    @Override
    public boolean authenticate(String email, String password) {
    	UserDaoImpl dao = new UserDaoImpl();
    	User user = dao.getUser(email);
    	if (
    			user != null &&
    			user.getEmail() != null &&
    			user.getPassword() != null &&
    			user.getEmail().equals(email) &&
    			user.getPassword().equals(password)) {
    		return true;
    	}
    	return false;
    }

The application connects to the database and tries to find user `User user = dao.getUser(email);`. If the user is found the password is checked. If everything is ok user is signed.

More about authentication can be found [here](https://ci.apache.org/projects/wicket/guide/7.x/guide/security.html#security_1).

#### Autorization

In aplication there are two roles: ADMIN and USER. User with ADMIN role can create, edit articles, create categories and directories, upload images, .... User with USER role can just add comments. Implementing method for getting roles can be found in **BasicAutorizationAndAuthenticationSession.java**:

    @Override
    public Roles getRoles() {
        Roles roles = new Roles();
        if (isSignedIn()) {
            roles.add(Roles.USER);
            if (email.equals("admin@admin.admin")) {
                roles.add(Roles.ADMIN);
            }
        }
        return roles;
    }

In this implementation the user with email "admin@admin.admin" has ADMIN role (and also USER role).

To create your own admin user (user with ADMIN role) change the email (or completely change the method implementation).

In script for creating tables there is also part which fills some data to the tables and creates users.

    INSERT INTO t_user (username, email, password) VALUES
      ('admin', 'admin@admin.admin', '1234'),
      ('user', 'user@user.user', 'user');

It creates two users:
* admin - email: admin@admin.admin, password: 1234
* user - email: user@user.user, password: user

If you created users using the script mentioned above you can log in as normal user using email `user@user.user` and password `user`. If you want to log in as admin use email `admin@admin.admin` and password: `1234`

More about Wicket roles can be found [here](https://ci.apache.org/projects/wicket/guide/7.x/guide/security.html#security_2).