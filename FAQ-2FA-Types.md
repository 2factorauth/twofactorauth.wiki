## How to choose the correct type of 2FA
Here are all the 2FA types with a small description of every one of them.  
Please keep in mind that many methods of 2FA can fit into multiple types.
### Hardware 
Hardware based authentication would include the following:
* [U2F][u2f] Keys - Often something like a [security token][token] such as a [Yubikey][yubico]. 
* [TAN generators][tan-gen] - Usually in combination with a bank card.
* Paper OTP cards
* [Yubikeys][yubico] - Non U2F Yubikeys
* Other [physical OTP devices](https://en.wikipedia.org/wiki/Multi-factor_authentication#Disconnected_tokens)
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
[tan-gen]: https://en.wikipedia.org/wiki/Transaction_authentication_number#TAN_generators
[token]: https://en.wikipedia.org/wiki/Security_token
[googleauth]: https://en.wikipedia.org/wiki/Google_Authenticator
[authy]: https://www.authy.com
[yubico]: https://www.yubico.com
[rfc-6238]: https://tools.ietf.org/html/rfc6238
[zoho]: https://www.zoho.com/accounts/oneauth.html