1.In the footer partial, change about_path to contact_path and verify that the tests catch the error.
```
https://drive.google.com/open?id=10yh1b2H2WASppK08Tto6eiGDJ0xpYUz8
```
2.It’s convenient to use the full_title helper in the tests by including the Application helper into the test helper, as shown in Listing 5.35. We can then test for the right title using code like Listing 5.36. This is brittle, though, because now any typo in the base title (such as “Ruby on Rails Tutoial”) won’t be caught by the test suite. Fix this problem by writing a direct test of the full_title helper, which involves creating a file to test the application helper and then filling in the code indicated with FILL_IN in Listing 5.37. (Listing 5.37 uses assert_equal <expected>, <actual>, which verifies that the expected result matches the actual value when compared with the == operator.)
```
https://drive.google.com/open?id=1J-OdJcEusWH_Jlqlk6IseAGUKz_uFKBM