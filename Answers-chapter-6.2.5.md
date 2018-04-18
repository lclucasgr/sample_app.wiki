1.Add a test for the email downcasing from Listing 6.32, as shown in Listing 6.33. This test uses the reload method for reloading a value from the database and the assert_equal method for testing equality. To verify that Listing 6.33 tests the right thing, comment out the before_save line to get to red, then uncomment it to get to green.
```
https://drive.google.com/open?id=1O8-AFI4FVyT1KUluKl6xkAhwPQC46wki
https://drive.google.com/open?id=11nCPJeyMUotv8x6mugLxr-52JNabQf1P

```
2.By running the test suite, verify that the before_save callback can be written using the “bang” method email.downcase! to modify the email attribute directly, as shown in Listing 6.34.
```
https://drive.google.com/open?id=1e9tf0hJfxeS_fxG4NcADsgt-Oikd8fN-