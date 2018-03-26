1.Adding the root route in Listing 3.41 leads to the creation of a Rails helper called root_url (in analogy with helpers like static_pages_home_url). By filling in the code marked FILL_IN in Listing 3.42, write a test for the root route.
```
https://drive.google.com/open?id=1cEgqR2aaB2bgn0clzFYkdyRhXdhmS1Mf
https://drive.google.com/open?id=1xRBkVTy-H57ofHfVpcQDi3p40BZ-iRBD
```
2.Due to the code in Listing 3.41, the test in the previous exercise is already green. In such a case, it’s harder to be confident that we’re actually testing what we think we’re testing, so modify the code in Listing 3.41 by commenting out the root route to get to red (Listing 3.43). (We’ll talk more about Ruby comments in Section 4.2.1.) Then uncomment it (thereby restoring the original Listing 3.41) and verify that you get back to green.
```
https://drive.google.com/open?id=1A6oPj9-e69zGszOKflW8Aq4X9CQefGnq
https://drive.google.com/open?id=1cU5C93JMDlMM5qnpF1ojnXOnxsqzGSJR