# zLoader

**Your Device. Your Apps.**

zLoader is the native macOS companion to Zag Store. This private repository is reserved for its independent release distribution, documentation and issue tracking. The application source and shared installer engine are currently maintained in [zagstore/zag-store](https://github.com/zagstore/zag-store).

## Release status

Private development only. There are no authorized public downloads or live update feeds yet.

## Update channels

Proposed distribution endpoints (not yet deployed):

- Beta: `https://zloader.zagstore.app/updates/beta/appcast.xml`
- Stable: `https://zloader.zagstore.app/updates/stable/appcast.xml`

Both feeds will be independent of the iOS Zag Store update service. Each release requires a signed archive, signed release notes, a signed appcast, and a checksum manifest. Upload immutable assets before atomically publishing the corresponding feed; never reuse build numbers or publish staging fixtures.

## Release gates

- Validate the complete desktop upgrade under the production application identity.
- Verify signing identity and saved-session usability after upgrade.
- Confirm Developer ID signing and stapled notarization.
- Establish the dedicated production Ed25519 trust key and restricted release access.
- Validate private HTTPS delivery, update failure handling and channel isolation.
- Complete source availability and third-party licence review.
- Obtain explicit approval before public distribution.

Private signing keys must never be committed or uploaded to this repository. The staging signing keys and local rehearsal artifacts are not release assets.
