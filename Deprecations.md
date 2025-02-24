v3.12
-----
- `/validate/samlcheck`
  - also deprecate the `Include SAML attributes in the authentication response` configuration (Adds the SAML attributes to `response->result->value->attributes`
  - Use `add_user_in_response` and/or `add_resolver_in_response` (Adds user attributes to `response->detail`
- `no_detail_on_fail` and `no_detail_on_success` break challenge-response authentication.

