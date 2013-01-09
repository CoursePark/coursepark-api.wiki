Our API accepts two methods of authentication. One is by the usual CoursePark email/password and the second is by API key/secret. Both authentication methods are done using Basic HTTP Auth.

### CoursePark Email & Password

You simply provide the user's email and password in CoursePark. Here is an example using `curl`:

```
curl --user chesley@example.com:MySecurePassword https://secure.coursepark.com/api/learning-network/35/course
```

### CoursePark API key and secret

If you are provided with an API key and secret, you use these as your credentials. Be sure not to disclose your secret to anyone. New API key and secret pairs can be generated upon request. Here is an example using `curl`:

```
curl --user 1a79a4d60de6718e8e5b326e338ae533:66b375b08fc869632935c9e6a9c7f8da https://secure.coursepark.com/api/learning-network/35/course
```