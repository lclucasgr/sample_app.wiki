1.Write a test for the flash implemented in Section 7.4.2. How detailed you want to make your tests is up to you; a suggested ultra-minimalist template appears in Listing 7.34, which you should complete by replacing FILL_IN with the appropriate code. (Even testing for the right key, much less the text, is likely to be brittle, so I prefer to test only that the flash isn’t empty.)
```
https://drive.google.com/open?id=1wX0iSqiDAYWh0KpVf9RDX3kGR-a2AET8
```
2.As noted above, the flash HTML in Listing 7.31 is ugly. Verify by running the test suite that the cleaner code in Listing 7.35, which uses the Rails content_tag helper, also works.
```
https://drive.google.com/open?id=1AsBNm2hrSwPRbduFb2a0GJjRmf3dUXgd
```
3.Verify that the test fails if you comment out the redirect line in Listing 7.28.
```
https://drive.google.com/open?id=1X2MW0xs2DZV77mDJN-CgoyP1nUPpxv28
```
4.Suppose we changed @user.save to false in Listing 7.28. How does this change verify that the assert_difference block is testing the right thing?
```
If @ user.save is false, the validations are capturing information from users with errors that are trying to be saved in the database, we are sure to see that User.count is different from before