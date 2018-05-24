1.Preview the email templates in your browser. What do the Date fields read for your previews?

[Image](https://drive.google.com/uc?export=view&id=1Ikn--G1zZv7fxMBNjmmoI_8xyqYNXT-Q)

2.Submit a valid email address to the new password reset form. What is the content of the generated email in the server log?
```
Sent mail to lclucasgr@gmail.com (8.8ms)
Date: Thu, 24 May 2018 16:11:18 -0300
From: noreply@example.com
To: lclucasgr@gmail.com
Message-ID: <5b070e56cd1be_f2c1e66bc0703ea@lucas-VirtualBox.mail>
Subject: Password reset
Mime-Version: 1.0
Content-Type: multipart/alternative;
 boundary="--==_mimepart_5b070e56cbf47_f2c1e66bc070251";
 charset=UTF-8
Content-Transfer-Encoding: 7bit


----==_mimepart_5b070e56cbf47_f2c1e66bc070251
Content-Type: text/plain;
 charset=UTF-8
Content-Transfer-Encoding: 7bit

To reset your password click the link below:

https://localhost:3000/password_resets/IHGbeJChRf5wiXqokYf_vQ/edit?email=lclucasgr%40gmail.com

This link will expire in two hours.

If you did not request your password to be reset, please ignore this email and
your password will stay as it is.

----==_mimepart_5b070e56cbf47_f2c1e66bc070251
Content-Type: text/html;
 charset=UTF-8
Content-Transfer-Encoding: 7bit

<!DOCTYPE html>
<html>
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <style>
      /* Email styles need to be inline */
    </style>
  </head>

  <body>
    <h1>Password reset</h1>

<p>To reset your password click the link below:</p>

<a href="https://localhost:3000/password_resets/IHGbeJChRf5wiXqokYf_vQ/edit?email=lclucasgr%40gmail.com">Reset password</a>

<p>This link will expire in two hours.</p>

<p>
If you did not request your password to be reset, please ignore this email and
your password will stay as it is.
</p>
  </body>
</html>

----==_mimepart_5b070e56cbf47_f2c1e66bc070251--

Redirected to http://localhost:3000/

```
3.At the console, find the user object corresponding to the email address from the previous exercise and verify that it has valid reset_digest and reset_sent_at attributes.

[Image](https://drive.google.com/uc?export=view&id=1LrqNQ2_VUlvS0vYwtkqmvieot3cH-XbZ)
