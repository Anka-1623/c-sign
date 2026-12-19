# SEP-43 integration (proposal, separate from the new SEP)

As agreed in [#2027](https://github.com/stellar/stellar-protocol/issues/2027), the SEP-43 change is proposed in its own pull request and merged only after the new SEP ([SPEC.md](SPEC.md)) reaches Final. Changes to SEP-43 go through its authors.

## Where SEP-43 stands

[#2081](https://github.com/stellar/stellar-protocol/pull/2081) is a draft of SEP-43 1.3.0 that adds contract accounts. As of 19 December 2026 it:

- says that the `signMessage` scheme is SEP-53 for `G…` accounts and is not defined for `C…` accounts;
- adds error code `-5`, for a method the wallet does not support for an account, with `signMessage` on a contract account as the example;
- returns from `signAuthEntry`, for a `C…` account, the `SCVal` that goes into the credentials' `signature` field;
- adds `submitOperations` and `getOperationsStatus`.

This proposal builds on that text and replaces only the first point.

## Proposed change

For a `G…` address `signMessage` is SEP-53, unchanged. For a `C…` address the wallet builds and signs the entry defined by the new SEP:

```ts
signMessage: (
  message: string,             // C…: the `statement`
  opts?: {
    networkPassphrase?: string,
    address?: string,
    // New, for C… addresses only. The other message fields of the new SEP:
    nonce?: string,            // required for a C… address
    issuedAt?: number,         // default: the wallet's clock
    expirationTime?: number,
    notBefore?: number,
    requestId?: string,
    uri?: string,
    resources?: string[],
  }) =>
  Promise<{
    signedMessage: string,     // C…: base64 XDR SorobanAuthorizationEntry
    signerAddress: string,     // C…
  } & error?: Error>
```

- The wallet, not the dapp, sets `domain` (from the requesting origin) and `version`, and chooses the verifier instance, the entry's nonce and its expiration. The dapp does not need to know a verifier address, and the instance is inside the returned entry.
- Nothing changes for a dapp that only handles `G…` accounts. A dapp that handles `C…` accounts passes a nonce; relying parties branch on the address prefix.
- `signedMessage` is base64 for both address types. SEP-43 says hex today, and wallets return either.

Errors, with the codes of the 1.3.0 draft:

| Code | When |
|---|---|
| `-2` | The wallet's RPC could not confirm the verifier instance |
| `-3` | The message breaks the rules of the new SEP, or `nonce` is missing |
| `-4` | The user declined |
| `-5` | The wallet does not implement the new SEP, or no rule of the account lets its signers sign messages |

`signAuthEntry`, `signTransaction` and `submitOperations` refuse a call to `verify_message` with `-5` ([SPEC.md](SPEC.md) §5 item 5). Otherwise any site could ask for a signature addressed to another domain.

## Alternatives

- **`message` as an encoded structure** (the XDR of `msg`, or the unsigned entry). One parameter carries everything, but the dapp then has to know the encoding, and for the entry also a verifier instance.
- **A new function, `signMessageForContract`.** Clearer separation, but two methods for the same thing, which the discussion in [#1928](https://github.com/stellar/stellar-protocol/issues/1928) tries to avoid.

Not discussed with the SEP-43 authors yet: how the message fields are passed.
