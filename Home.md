Welcome to the Consul API wiki!

This project is forked from the original [project](https://github.com/Ecwid/consul-api) and contains the following changes/modifications:
* Upgraded Apache HTTP Client 4.x to 5.x
* Migrated from GSON to Jackson
* Java best practices and secure-coding standards
* Allow customization on the internal Apache HTTP Client used by the Consul API client
* Allow specifying an SSLContext when constructing the HTTP Client
* Properly handle setting the token as 'X-Consul-Token' on all API calls
* Utilize char[] for handling secret tokens to prevent String interning (pooling)
* Removed several Consul API deprecations (i.e. Meta and Tags specifiers)
  - Add Filter to replace Meta and Tag specifiers
* Code cleanup (formatting and addressing several issues found with error-prone)
