## How to choose the correct type of 2FA
Here are all the 2FA types with a small description of every one of them.  
Please keep in mind that many methods of 2FA can fit into multiple types.

### `u2f`
This includes [U2F][u2f] keys, often something like a [security token][token] such as a [Yubikey][yubico].

### `custom-hardware`
Hardware based authentication would include the following:
* [Yubikeys][yubico] - _Non-U2F_ Yubikeys
* [TAN generators][tan-gen] - Usually in combination with a bank card.
* Paper OTP cards
* Other [physical OTP devices](https://en.wikipedia.org/wiki/Multi-factor_authentication#Disconnected_tokens)

### `totp`
This means _time-based one-time passwords_ (according to [RFC-6238][rfc-6238]), often indicated by support for [Google Authenticator][googleauth].

### `custom-software`
Software based authentication other than `totp` would include the following:
* Authenticator apps like [Authy][authy] or [Zoho OneAuth][zoho] that use their own protocol.
* Smartphone apps that offer verification by confirming a popup prompt.

### `email`
Electronic mail based authentication. 

### `sms`
SMS Text Message based authentication.

### `call`
Phone call based authentication, e.g. by reading a one-time password or by responding via the phone keypad.  
Please note: This is not for apps purely on a phone. Those should be under `totp` or `proprietary`.

[u2f]: https://en.wikipedia.org/wiki/Universal_2nd_Factor
[tan-gen]: https://en.wikipedia.org/wiki/Transaction_authentication_number#TAN_generators
[token]: https://en.wikipedia.org/wiki/Security_token
[googleauth]: https://en.wikipedia.org/wiki/Google_Authenticator
[authy]: https://www.authy.com
[yubico]: https://www.yubico.com
[rfc-6238]: https://tools.ietf.org/html/rfc6238
[zoho]: https://www.zoho.com/accounts/oneauth.html