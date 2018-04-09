1.If you didn’t solve the exercise in Section 5.4.1.1, change the test in Listing 5.41 to use the named route signup_path. Because of the route defined in Listing 5.43, this test should initially be green.
```
https://drive.google.com/open?id=1PqcvrnS2UhJSg7ATwP_VXMEnn4ro4-2t
```
2.In order to verify the correctness of the test in the previous exercise, comment out the signup route to get to red, then uncomment to get to green.
```
https://drive.google.com/open?id=1bxZa9xmxGhz7M78Z0i4xHApliMmqki7g
https://drive.google.com/open?id=1eALFi_fI13hiwJ1_YECvH3gLA6LbnJNV
```
3.In the integration test from Listing 5.32, add code to visit the signup page using the get method and verify that the resulting page title is correct. Hint: Use the full_title helper as in Listing 5.36.
```
https://drive.google.com/open?id=1ptduPO6QJx3PUxCxFVXtkT1Li3GxwfqR