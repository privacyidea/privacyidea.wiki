## Extended Conditions for [[Policies|concept: policies]]

In [#2676](https://github.com/privacyidea/privacyidea/issues/2676) we discussed how to untangle the extended policy conditions.

There are still a few issues with the extended conditions:
- [`no_detail_on_fail`](https://privacyidea.readthedocs.io/en/latest/policies/authorization.html#no-detail-on-fail) The post-policy uses the [`action_only`](https://github.com/privacyidea/privacyidea/blob/9b06bf3a97c2f2276dcfdf565a761352e9e75566/privacyidea/lib/policy.py#L2819) match which does not add the user or serial to the `Match` object. Thus, the extended conditions `userinfo`, `tokeninfo` and `token` are not applicable and result in a `PolicyError` if set. `HTTP Request header` and `HTTP Environment` could be available, but aren't set.
- 
