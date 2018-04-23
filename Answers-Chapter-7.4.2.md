1.In the console, confirm that you can use interpolation (Section 4.2.2) to interpolate a raw symbol. For example, what is the return value of "#{:success}"?
```
https://drive.google.com/open?id=1W-5vBsHod2wo3U8bQCZcr1YBBy-8GulJ
```
2.How does the previous exercise relate to the flash iteration shown in Listing 7.30?
```
Because the div that contains the flash messages could be rewritten in this way:
<div class="<%= "alert alert-#{message_type}" %>"></div>
```