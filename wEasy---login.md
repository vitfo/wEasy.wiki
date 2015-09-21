# wEasy - login

In script for creating tables there is also part which fills some data to the tables and creates users. 

    INSERT INTO t_user (username, email, password) VALUES
      ('admin', 'admin@admin.admin', '1234'),
      ('user', 'user@user.user', 'user');

It creates two users:

* admin - email: admin@admin.admin, password: 1234
* user - email: user@user.user, password: user

In aplication there are two roles: ADMIN and USER. User with ADMIN role can create, edit articles, create categories and directories, upload images, .... User with USER role can just add comments.

`BasicAutorizationAndAuthenticationSession.java`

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

In our case user "admin" has role ADMIN and USER. User "user" has just role USER.

All registered users have USER role, user with email "admin@admin.admin" has also ADMIN role:

More about Wicket roles can be found in [wicket tutorial](https://ci.apache.org/projects/wicket/guide/7.x/guide/security.html#security_2).