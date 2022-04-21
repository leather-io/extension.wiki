
# App Developers' Guide

This documentation explains how developers can interact with the Hiro Wallet. 

Looking to integrate the Hiro Wallet with your app? [Check out `@stacks/connect` →](https://github.com/hirosystems/connect)

## Getting started

When the Hiro Wallet is installed, a script is injected to the page, and a new object `StacksProvider` assigned to the global `window` variable.

```ts
if (window.StacksProvider) {
  // User has Hiro Wallet installed 🥳 
} else {
  // User does not have Hiro Wallet installed
}
```

## `StacksProvider` API Reference

The _StacksProvider_ is a JavaScript object injected into web pages of users with the Hiro Wallet web extension installed.

### `authenticationRequest`

This method accepts an encoded JWT payload, and returns a JWT payload signed with the users `dataPrivateKey`

`StacksProvider.authenticationRequest(encodedJwt: string) => Promise<string>`

### `transactionRequest`

This method accepts an JWT payload with an unsigned transaction encrypted with the app's `appPrivateKey`. This is decoded, decrypted, validated, and then signed by the wallet.

`StacksProvider.transactionRequest(encodedJwt: string) => Promise<SponsoredFinishedTxPayload | FinishedTxPayload>`