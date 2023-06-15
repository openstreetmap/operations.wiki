*DRAFT*

# User List
```
/opt/wp-cli/wp --path=/srv/blog.example.org/wp/ user list`
```

# Add User
```
/opt/wp-cli/wp --path=/srv/blog.example.org/wp/ user create *username* email@example.com --role=administrator
```
Random password is returned via CLI command.

# Disable User (aka remove roles)
```
/opt/wp-cli/wp --path=/srv/blog.example.org/wp/ *user/id* remove-role *role or empty = all roles* 
```
