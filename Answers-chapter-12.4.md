1.Sign up for a new account in production. Did you get the email?

[Image](https://drive.google.com/uc?export=view&id=1pPtQCUo0AnEZ7sUPetmAqHzyy7p9BGVS)

2.Click on the link in the activation email to confirm that it works. What is the corresponding entry in the server log? Hint: Run heroku logs at the command line.
```
2018-05-25T03:33:50.077039+00:00 app[web.1]: D, [2018-05-25T03:33:50.076924 #10] DEBUG -- : [5d2a7498-f600-48de-b060-afe565aeee75]   SQL (2.0ms)  UPDATE "users" SET "activated" = 't', "activated_at" = '2018-05-25 03:33:50.073607' WHERE "users"."id" = $1  [["id", 4]]
```

[Image](https://drive.google.com/uc?export=view&id=1_t5ZW0V4oyMBBkxoWth8dqvqRRioEzs6)


3.Are you able to successfully update your password?
```
Yes
```