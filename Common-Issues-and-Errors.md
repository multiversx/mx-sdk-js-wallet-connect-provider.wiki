## Common Errors

`Uncaught (in promise) Error: no matching key.history: XXXXX`

WalletConnect might trigger this error in some cases in the latest version of `@multiversx/sdk-wallet-connect-provider` `>=4.0.0` that includes `@walletconnect` `>=2.8.6`

This can be resolved by clearing local storage cache and refreshing in development.

On the production side, it has no functionality impact, the error is triggered in some cases in WalletConnect's handling of the cleanup process.

Once the issue is fixed on the `@walletconnect` packages, a new minor release will follow shortly.

See sore issues here:
https://docs.walletconnect.com/2.0/advanced/migration-from-v1.x/dapps/dapp-checklist#common-errors-and-fixes

Discussions about this particular Error:
* https://github.com/orgs/WalletConnect/discussions/2728
* https://github.com/orgs/WalletConnect/discussions/2998
