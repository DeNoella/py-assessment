# Explanation.md

## What was the bug?

In `app/http_client.py`, the token refresh condition inside `request()` did not handle the case where `self.oauth2_token` is a `dict`. When the token was a dict, the client skipped the refresh and also skipped setting the `Authorization` header, so API requests made with a dict token were sent without any authentication.

## Why did it happen?

The refresh condition was:
```python
if not self.oauth2_token or (
    isinstance(self.oauth2_token, OAuth2Token) and self.oauth2_token.expired
):
```

A non-empty dict is truthy, so `not self.oauth2_token` is `False`. The second clause only checks `OAuth2Token` instances. A dict token therefore passes through both checks without triggering a refresh. The subsequent `isinstance(self.oauth2_token, OAuth2Token)` guard then also fails, so no `Authorization` header is ever set.

## Why does your fix solve it?

The fix adds `or not isinstance(self.oauth2_token, OAuth2Token)` to the refresh condition:

```python
if not self.oauth2_token or (
    isinstance(self.oauth2_token, OAuth2Token) and self.oauth2_token.expired
) or not isinstance(self.oauth2_token, OAuth2Token):
```

This ensures that any token value that is not a proper `OAuth2Token` instance (including dicts, or any unexpected type) triggers a refresh, after which the token is a valid `OAuth2Token` and the header is set correctly.

## One edge case the tests still don't cover

A valid `OAuth2Token` that is expired **and** the `refresh_oauth2()` call itself fails (e.g., raises an exception due to a network error). In that case the old expired token remains, the header would not be set, and the test would give a misleading error rather than a clear refresh-failure signal.