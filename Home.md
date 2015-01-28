Overview
========

The Google Authenticator project includes implementations of one-time passcode generators for Android. One-time passcodes are generated using open standards developed by the [http://www.openauthentication.org/ Initiative for Open Authentication (OATH)]  (which is unrelated to [http://oauth.net/ OAuth]). 

This implementation support the HMAC-Based One-time Password (HOTP) algorithm specified in [https://tools.ietf.org/html/rfc4226 RFC 4226] and the Time-based One-time Password (TOTP) algorithm specified in [https://tools.ietf.org/html/rfc6238 RFC 6238].

Google Authenticator for Android
================================
The [https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2 Android mobile app] supports:
  * Multiple accounts
  * Support  for 30-second TOTP codes
  * Support for counter-based HOTP codes
  * Key provisioning via scanning a QR code
  * Manual key entry of [http://tools.ietf.org/html/rfc3548 RFC 3548] base32 key strings

*DISCLAIMER*: This open source project allows you to download the code that powered version 2.21 of the application.  Subsequent versions contain Google-specific workflows that are not part of the project.

