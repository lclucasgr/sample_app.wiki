1.As noted above, there’s a minor security issue associated with using target="_blank" to open URLs, which is that the target site gains control of what’s known as the “window object” associated with the HTML document. The result is that the target site could potentially introduce malicious content, such as a phishing page. This is extremely unlikely to happen when linking to a reputable site like Gravatar, but it turns out that we can eliminate the risk entirely by setting the rel attribute (“relationship”) to "noopener" in the origin link. Add this attribute to the Gravatar edit link in Listing 10.2.
```
https://drive.google.com/open?id=1jGT3zY4mHLNbKOAwryb7pVDJYRgXgJ2H
```
2.Remove the duplicated form code by refactoring the new.html.erb and edit.html.erb views to use the partial in Listing 10.5, as shown in Listing 10.6 and Listing 10.7. Note the use of the provide method, which we used before in Section 3.4.3 to eliminate duplication in the layout.3 (If you solved the exercise corresponding to Listing 7.27, this exercise won’t work exactly as written, and you’ll have to apply your technical sophistication to resolve the discrepancy. My suggestion is to use the variable-passing technique shown in Listing 10.5 to pass the needed URL from Listing 10.6 and Listing 10.7 to the form in Listing 10.5.)
```
https://drive.google.com/open?id=14gsAMFZHkmHUWSkhQZkaSfXB38LbXF2X
https://drive.google.com/open?id=1QUaAJL0EnKBz-t9d3IREQVyq_Jqowt8S
https://drive.google.com/open?id=1GAZe6z_eTZdMt9bOG5CVXdvFSmU33-6e
```