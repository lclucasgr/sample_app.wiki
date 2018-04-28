1.In the console, assign user to the first user in the database, and verify by calling it directly that the remember method works. How do remember_token and remember_digest compare?
```
https://drive.google.com/open?id=1b8dzny28bJ08JaGtXlBYeq108iRsIuiZ

The string lenght using user.remember_token is 22
The string lenght using user.remember_digest is 60
```
2.In Listing 9.3, we defined the new token and digest class methods by explicitly prefixing them with User. This works fine and, because they are actually called using User.new_token and User.digest, it is probably the clearest way to define them. But there are two perhaps more idiomatically correct ways to define class methods, one slightly confusing and one extremely confusing. By running the test suite, verify that the implementations in Listing 9.4 (slightly confusing) and Listing 9.5 (extremely confusing) are correct. (Note that, in the context of Listing 9.4 and Listing 9.5, self is the User class, whereas the other uses of self in the User model refer to a user object instance. This is part of what makes them confusing.)
```
https://drive.google.com/open?id=19t4V9j3r4iZfRO59JAn_QGRBwB9HHJwE - listing 9.4

https://drive.google.com/open?id=1gzaPOTxNGPsXD1Y2n1GGrUjD2phxhw3- - listing 9.5
OBS: the first signal "-" after to "3" bellong to link code, it is the last link digit
```