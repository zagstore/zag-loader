# Zag Loader privacy

## Apple ID signing

Zag Loader communicates with Apple services for authentication and provisioning. Passwords and verification codes are entered through secure prompts. Supported saved developer sessions and signing credentials use local Keychain-backed storage. The integrated Anisette implementation does not require a public Anisette server. When you choose a supported Signing Setup handoff, the relevant setup is transferred to your selected iPhone or iPad. Apple account verification, signing limits and device requirements still apply.

## Optional usage statistics

The public desktop application asks whether to share usage statistics on first launch. Sharing requires consent. You can change the setting through **Analytics Privacy…** in the application's menu.

If enabled, usage reporting includes a generated pseudonymous client identifier, the type of usage event (such as first launch, installation or IPA delivery), operation identifier, Loader version/build, macOS version, Mac architecture, and applicable Store version and signing method. Queued usage reports are sent to Zag Store's analytics endpoint over HTTPS. The feature does not collect Apple IDs, passwords, verification codes, hardware device identifiers or pairing files.

Declining sharing stops future reporting and removes queued JSON reports. It does not promise deletion of previously submitted events. Website download counts and ordinary website network requests are separate from desktop usage-reporting consent.

## More information

The [exact 1.0.0 source revision](https://github.com/zagstore/zag-store/tree/487855f26e471fd978013b48f35a7084d2c20d8d) includes the desktop implementation. See the [Zag Store website](https://zagstore.app/) for the wider ecosystem and [SECURITY.md](SECURITY.md) for private vulnerability reporting.
