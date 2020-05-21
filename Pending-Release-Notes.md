## New Features
-

## Improvements
- Removed frontend validation from **Data Feed** URLs #3691
- [SAML groups can now be filtered](https://automate.chef.io/docs/saml/#saml-configuration-settings) #3611 

## Bug Fixes
- Fixed a bug that made it difficult to delete the last token on the tokens list page #2798
- Fixed a bug that caused the modal to remain open after deleting a **Notification** #3659
- Fixed a bug that caused Compliance Reports to not be redistributed across pages after filtering by status #3144
- Fixed a bug that caused user sign in to fail when there is a session for a user but no associated reference #3668
- Fixed a bug that caused our dropdowns to not toggle close like they toggle open #3533
- Correctly support 64bit IDs in Applications #3718
- APIs no longer allow unknown fields #3690: There's exceptions to this, but most of our APIs no longer ignore unknown fields sent in JSON payloads. The rationale for this is that when a client, a user with curl, or a script, gives us a certain field, we better care about it; and not silently ignore it because we cannot make sense of it. There's a way to opt-out of this: passing a `Content-Type: application/json+lax` request header will make the request be dealt with as it was before, allowing for (and ignoring) unknown fields. 
 
## Backward Incompatibilities
-

