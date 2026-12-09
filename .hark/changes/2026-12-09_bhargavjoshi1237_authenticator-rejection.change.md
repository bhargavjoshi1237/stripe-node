---
title: Reject the request when a custom `authenticator` rejects
semver_level: patch
---

A request whose `authenticator` returned a rejected promise never settled, and the `Unable to authenticate the request` error surfaced as an unhandled rejection instead. The request now rejects with that `StripeError`.
