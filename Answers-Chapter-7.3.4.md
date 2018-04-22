1.Write a test for the error messages implemented in Listing 7.20. How detailed you want to make your tests is up to you; a suggested template appears in Listing 7.25.
```
https://drive.google.com/open?id=1Eq1Vxd9bFTlVNAtWgvaoGDV8CMq0RlbG
```
2.The URLs for an unsubmitted signup form and for a submitted signup form are /signup and /users, respectively, which don’t match. This is due to our use of a custom named route in the former case (added in Listing 5.43) and a default RESTful route in the latter case (Listing 7.3). Resolve this discrepancy by adding the code shown in Listing 7.26 and Listing 7.27. Submit the new form to confirm that both cases now use the same /signup URL. Are the tests still green? Why?
```
https://drive.google.com/open?id=1U4EXqpn2TNUjHgAJ_oHP2eHFo2eSgLNC - before submit
https://drive.google.com/open?id=10etGvP3Ks0Na0Se5F-AxAQKP8mGpknS3 - after submit
https://drive.google.com/open?id=1361c8W4s2eUTZGZKR3eU1AcMtdrPi4tF 
https://drive.google.com/open?id=1fOAZZhiFsEBpfwz524_YF3tPX91-JdZG
```

3.Update the post in Listing 7.25 to use the new URL from the previous exercise. Confirm that the tests are still green.
```
https://drive.google.com/open?id=1Y5xM71D6iHZCd14WUXbutgjTLQBRos_3
```

4.Confirm by reverting Listing 7.27 to its previous form (Listing 7.20) that the tests are still green. This is a problem, because the URL being posted to isn’t right. Add an assert_select to the test in Listing 7.25 to catch this bug and get to red, then change the form back to Listing 7.27 to get the tests green again. Hint: Test for the presence of ’form[action="/signup"]’ before posting to the form in the test.
```
https://drive.google.com/open?id=15ZWzGr63CSLaHXboveqrPM2p-nXKy_SQ
https://drive.google.com/open?id=1218ZvXElJ-wNiD2tfvm8f8InvbW7ILSS