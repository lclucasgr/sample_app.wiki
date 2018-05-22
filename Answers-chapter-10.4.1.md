1.By issuing a PATCH request directly to the user path as shown in Listing 10.56, verify that the admin attribute isn’t editable through the web. To be sure your test is covering the right thing, your first step should be to add admin to the list of permitted parameters in user_params so that the initial test is red.
```
https://drive.google.com/open?id=185nAMDfKnCvubhT8__8vQNdazTFS47Y7 - with admin in params allowed
https://drive.google.com/open?id=1i_-Rj9zXhvC5AVRHUbLLOF4jVJOWGIz2 - without admin in params allowed
```