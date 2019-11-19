## Categories
Here are all the categories with a small description of every one of them.  
Please keep in mind that many types of 2FA can fit into multiple categories.
### Hardware 
Hardware based authentication would include the following:
* [U2F][u2f] Keys - Often something like a [security token][token] such as [Yubico][yubico]. 
### Software
Software based authentication would include the following:
* TOTP - ([RFC-6238][rfc-6238]) Often something like [Google Authenticator][googleauth].
* Proprietary - Often something like [Authy][authy] or a mobile app like [Zoho OneAuth][zoho].
### Email
Electronic mail based authentication. 
### SMS
SMS Text Message based authentication.
### Phone
Phone call based authentication. (This is not for apps purely on a phone, like [Google Authenticator][googleauth]. Those should be under `Software`.)

[u2f]: https://en.wikipedia.org/wiki/Universal_2nd_Factor
[token]: https://en.wikipedia.org/wiki/Security_token
[googleauth]: https://en.wikipedia.org/wiki/Google_Authenticator
[authy]: https://www.authy.com
[yubico]: https://www.yubico.com
[rfc-6238]: https://tools.ietf.org/html/rfc6238
[zoho]: https://www.zoho.com/accounts/oneauth.html