# Introduction

Documentation for the IPA JSON API.

Json requests are from the python module with name "method_name" from the Ipa Python modules.  These match the ipa-client commands named 'method-name'.

`ipa -vv user-show admin` from the mailing list is the json method `user_show`.

Method format is fixed for all options and follows roughly Python calling convention for functions:
 1. 'method': 'name_of_method'
 1. 'params': []
 1. an id tag, usually 0.

The parameters are an array containing:
 1. fixed array of positional parameters
 2. hash of named parameters (i.e., the json API is a direct map to the python internals.)

All json calls return a response hash:
-  `ipa: INFO: Response: {}`

The response contains:
 1. error, "error string if not null"
 2. id, a number which should match the request ID
 3. principal, a keberos principal used to authenticate (user@REALM format)
 4. result, a result hash that can be extremely large and deep structure, particularly for LDAP queries
 5. version, the API version string

# References

* [IPA via cURL](http://adam.younglogic.com/2010/07/talking-to-freeipa-json-web-api-via-curl/)
* [Talking to IPA with sessions](https://vda.li/en/posts/2015/05/28/talking-to-freeipa-api-with-sessions/)
* RedHat mailing list on [ipa-client debugging](https://www.redhat.com/archives/freeipa-users/2015-April/msg00582.html)
* [jonwuz original IPA module](https://github.com/jonwuz)