1.By pasting in the valid addresses from Listing 6.18 and invalid addresses from Listing 6.19 into the test string area at Rubular, confirm that the regex from Listing 6.21 matches all of the valid addresses and none of the invalid ones.
```
https://drive.google.com/open?id=1UI2eXvft2gTPKZ_g0fwCu039UqlxCFQ0
```
2.As noted above, the email regex in Listing 6.21 allows invalid email addresses with consecutive dots in the domain name, i.e., addresses of the form foo@bar..com. .Add this address to the list of invalid addresses in Listing 6.19 to get a failing test, and then use the more complicated regex shown in Listing 6.23 to get the test to pass.
```
https://drive.google.com/open?id=1vRnYHD2XLbOWYuYJf0ZCc0v8n_OFuXb9
```
3.Add foo@bar..com to the list of addresses at Rubular, and confirm that the regex shown in Listing 6.23 matches all the valid addresses and none of the invalid ones.
```
https://drive.google.com/open?id=1Za7HbmDbGdPL59ekV84b8or1lFF-cWgM