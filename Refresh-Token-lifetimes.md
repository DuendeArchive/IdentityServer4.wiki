`RefreshTokenUsage` determines if, when you use a refresh token to get a new access token, you get a new refresh token (OneTimeOnly) or the same one (ReUse). Whatever value you choose, IdSrv will send the refresh token handle back when you access the token endpoint, so the best way to avoid errors is to always replace you refresh token with the one you get back - even if they are the same.

Let's focus on the different expiration strategies, now.

`RefreshTokenExpiration.Sliding` means 2 things:

* When the refresh token is first created, it will have a lifetime of SlidingRefreshTokenLifetime
* When you use the refresh token lifetime, its new lifetime will be now + SlidingRefreshTokenLifetime or creation time + `AbsoluteRefreshTokenLifetime`, whichever the lower.

Quick example, let's say you have a `SlidingRefreshTokenLifetime `of 10 and a `AbsoluteRefreshTokenLifetime `of 30:

* The refresh token is created at time T0
* You use it at time T8 to get a new access token. Its new expiration time is T18
* You use it again at T17 which makes it expire at T27
* You use it once again at T25. Here the absolute expiration time, T30, is lower than the new sliding expiration time, T35, so T30 it is.

Let's say the token lifetime can be extended, but its entire lifetime will be never be greater than the absolute lifetime.

Finally, `RefreshToken.AbsoluteRefreshTokenLifetime` doesn't involve sliding expiration, so the `SlidingRefreshTokenLifetime `is not used. The refresh token will be valid for `AbsoluterefreshTokenLifetime` after it was created.

Corresponding Client properties  are described in [Client-Token section in documentation](https://identityserver4.readthedocs.io/en/release/reference/client.html#token)

Sourced from  [Clarification regarding Refresh Token lifetimes #2411](https://github.com/IdentityServer/IdentityServer3/issues/2411#issuecomment-171483658)  