1.Associate a Gravatar with your primary email address if you haven’t already. What is the MD5 hash associated with the image?
```
https://drive.google.com/open?id=1VCZfARIvYJcf1uCSITUarHR3yLzKm3tH
```
2.Verify that the code in Listing 7.12 allows the gravatar_for helper defined in Section 7.1.4 to take an optional size parameter, allowing code like gravatar_for user, size: 50 in the view. (We’ll put this improved helper to use in Section 10.3.1.)
```
The code of the picture 7.1.2 allow manipulate to picture's size
```
3.The options hash used in the previous exercise is still commonly used, but as of Ruby 2.0 we can use keyword arguments instead. Confirm that the code in Listing 7.13 can be used in place of Listing 7.12. What are the diffs between the two?
```
Yes, the code in Listing 7.13 can be used in place of the code in Listing 7.12
The diffs between code 7.12, and 7.13
7.12 - The code allow manipulate to picture size
7.13 - The code allow change to picture size