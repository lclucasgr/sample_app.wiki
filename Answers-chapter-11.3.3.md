1.In Listing 11.35, the activate method makes two calls to the update_attribute, each of which requires a separate database transaction. By filling in the template shown in Listing 11.39, replace the two update_attribute calls with a single call to update_columns, which hits the database only once. After making the changes, verify that the test suite is still green.
```
![Image](https://drive.google.com/uc?export=view&id=1ZVrOmaotb5HsZhwzQNSwIg6uatRR8HdN)
```
2.Right now all users are displayed on the user index page at /users and are visible via the URL /users/:id, but it makes sense to show users only if they are activated. Arrange for this behavior by filling in the template shown in Listing 11.40.9 (This uses the Active Record where method, which we’ll learn more about in Section 13.3.3.)
```
![Image](https://drive.google.com/uc?export=view&id=1vOJLAF6q7RIb539Xs0yB2npc4oloX0e8)
```
3.To test the code in the previous exercise, write integration tests for both /users and /users/:id.
```
```
