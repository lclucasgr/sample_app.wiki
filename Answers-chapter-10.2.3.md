1.Write a test to make sure that friendly forwarding only forwards to the given URL the first time. On subsequent login attempts, the forwarding URL should revert to the default (i.e., the profile page). Hint: Add to the test in Listing 10.29 by checking for the right value of session[:forwarding_url].
```
https://drive.google.com/open?id=1k0f2EPFCSzh_OH67C7nTMtEX295e0All
```
2.Put a debugger (Section 7.1.3) in the Sessions controller’s new action, then log out and try to visit /users/1/edit. Confirm in the debugger that the value of session[:forwarding_url] is correct. What is the value of request.get? for the new action? (Sometimes the terminal can freeze up or act strangely when you’re using the debugger; use your technical sophistication (Box 1.1) to resolve any issues.)
```
https://drive.google.com/open?id=1jhCe9Pv-0JpkzhMtinGkNDwiIAuZ0oAc
request.get? true
```