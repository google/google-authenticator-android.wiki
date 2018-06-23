Overview
========

The Google Authenticator project includes implementations of one-time passcode generators for Android. One-time passcodes are generated using open standards developed by the [Initiative for Open Authentication (OATH)](http://www.openauthentication.org/)  (which is unrelated to [OAuth](http://oauth.net/)). 

This implementation support the HMAC-Based One-time Password (HOTP) algorithm specified in [RFC 4226](https://tools.ietf.org/html/rfc4226) and the Time-based One-time Password (TOTP) algorithm specified in [RFC 6238](https://tools.ietf.org/html/rfc6238).

Google Authenticator for Android
================================
The [Android mobile app](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2) supports:
  * Multiple accounts
  * Support  for 30-second TOTP codes
  * Support for counter-based HOTP codes
  * Key provisioning via scanning a QR code
  * Manual key entry of [RFC 3548](http://tools.ietf.org/html/rfc3548) base32 key strings

*DISCLAIMER*: This open source project allows you to download the code that powered version 2.21 of the application.  Subsequent versions contain Google-specific workflows that are not part of the project.

