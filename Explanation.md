# 1. What was the bug

httpClient only refreshed the token when:
_ the token was missing, or
_ the token was an instance of OAuth2Token and marked as expired.

# 2. Why did it happen?

If the token was a plain object (not an OAuth2Token instance), the condition didn’t match, so the refresh logic was never triggered.

# 3. Why does your fix actually solve it?

The fix also checks whether the token is not an instance of OAuth2Token and triggers a refresh in that case, ensuring plain-object tokens are refreshed.

# 4. What’s one realistic case / edge case your tests still don’t cover?

Concurrent requests could trigger multiple refreshes at the same time if the token becomes invalid while several requests are in flight.
