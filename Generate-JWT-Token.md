# Description

JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.

Although JWTs can be encrypted to also provide secrecy between parties, we will focus on signed tokens. Signed tokens can verify the integrity of the claims contained within it, while encrypted tokens hide those claims from other parties. When tokens are signed using public/private key pairs, the signature also certifies that only the party holding the private key is the one that signed it.

# user-resource

Here we are generate JWT token and for that we are passing username and password

## Request

![JWT Request](https://user-images.githubusercontent.com/65208936/158611281-5c135d6d-84e6-41a2-9963-efd89d4bdb7a.png)

## Response

![JWT Response](https://user-images.githubusercontent.com/65208936/158611787-242866ef-4305-4176-b67e-e8e35a426757.png)


