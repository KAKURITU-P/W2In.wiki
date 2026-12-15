# Package updates, rollback and versioning

**English** | [日本語](Updates-and-Versions)

> **Scope**: Specification + reference implementation behaviour. Normative: `spec/04-identity-permissions.md` §6.13 and `spec/06-compatibility.md`. Reference: `docs/21-package-updates.md`, `docs/19-specification-maturation.md` §19.12 and §19.18. Reference commit `e1abd50`.
> **Legend**: MUST / SHOULD / MAY are specification requirements. "Reference implementation" means W2IN Box behaviour. "Proposal" means an unapproved future design. "Unverified" means not confirmed on a device.

## 1. What counts as "the same Input"

| Concept | Meaning |
| --- | --- |
| **Package ID** | Logical package identifier (`manifest.id`) |
| **SHA-256 of signer public key** | Trust identity for a signed package |
| **Unsigned install ID** | Trust identity for an unsigned install |
| **Package SHA-256** | Content identity/integrity. Does not identify an author |
| **Version** | `manifest.version`, SemVer |

`specVersion`, protocol version and package version are independent. Package ID, trust identity, install ID, each install's current version, retained versions and the active Input are stored separately. The active Input never decides which version is current.

## 2. SemVer

Accepted: `MAJOR.MINOR.PATCH[-PRERELEASE][+BUILD]`

- Core numbers and numeric pre-release identifiers have no leading zeros.
- Core numbers are limited to `Int.MAX_VALUE`.
- Numeric pre-release identifiers are unlimited and compare by length, then digits.
- A pre-release sorts below its release.
- Build metadata is ignored for ordering and never turns an equal version into a downgrade.
- Empty identifiers (`1.0.0+a..b`) are rejected.
- An invalid version is `INVALID_VERSION`, never compared lexicographically.

Manifest acceptance and update ordering use the same parser, so they cannot disagree.

## 3. Update classification

| Situation | Classification |
| --- | --- |
| No existing install | `NEW_INSTALL` |
| Same version, same hash | `SAME_VERSION_SAME_HASH` |
| Same version, different hash | `SAME_VERSION_DIFFERENT_HASH` |
| Higher version | `UPGRADE` |
| Lower version | `DOWNGRADE` |
| Invalid SemVer | `INVALID_VERSION` |

The UI distinguishes install, update, reinstall, downgrade and trust change.

Trust relations are classified separately: same signer, signer changed, signature removed, signature added, unsigned-to-unsigned (same install ID), unsigned install ID changed. A signature that fails verification is rejected by `PackageReader` before any classification.

## 4. Update rules

Normative requirements from `spec/04-identity-permissions.md` §6.13 (summary):

- Version ordering uses SemVer precedence (MUST). Build metadata does not affect order.
- A runtime MUST NOT silently replace the current version with a lower one. Downgrades require explicit approval (MUST).
- A new version is staged, verified and approved before switching (MUST). The old version stays usable until approval (MUST).
- Re-approval is required (MUST) when the trust identity changes, a signature is added or removed, permissions are added, signed↔unsigned changes, or the unsigned install ID changes.
- A normal update of the same trust identity SHOULD keep saved data. Cross-trust migration is a separate explicit decision (MUST).
- Rollback is an explicit action (MUST) and MUST NOT guarantee saved-data compatibility.
- A failed update keeps the old version, approvals and saved data (MUST).
- Deleting the current version MUST NOT automatically promote a retained one.
- Dialogs, wording and list layout are implementation-defined (MAY).
- A key-rotation document is not a 1.0 requirement.

The following are reference-implementation details.

- Same trust identity and same hash: no duplicate install. Re-importing never switches the current version to a retained one; the version manager is the explicit path.
- Normal update: stage and validate first; keep the old package until the new one is approved; preserve private storage, presets, settings, selection and install ID for the same trust identity.
- New permissions always require re-approval. Approvals for unchanged permissions are reused; approvals are keyed by trust identity, not the whole package hash, so adding one permission does not discard the others.
- Signer change, signature removal, unsigned-to-signed, or a different unsigned install ID is **not a normal update**. Trust, approvals and WebView origin are not inherited. The old Input stays installed.
- Saved-data migration across a trust change is a separate explicit approval. Only W2IN private storage is copied into an empty target namespace, and the source is kept. WebView localStorage / IndexedDB cannot be copied by the runtime; the Input must export/import those itself.
- Unsigned-to-unsigned updates require explicit approval because authorship cannot be verified.
- Downgrades require explicit approval.
- A failed update keeps the old package, trust information, approvals and saved data.
- Recovering package files and recovering saved data are separate operations.
- Deleting an Input does not promote a retained version. Uninstall, retained-version deletion, rollback and saved-data deletion are separate actions.
- Rollback is explicit and does not guarantee saved-data compatibility.

## 5. Staging, switching and recovery

1. `PackageReader` validates the archive; `PackageStore.prepare` extracts to `.staging/<uuid>` and reads it back.
2. The update assessment compares the selected target with the new package.
3. Box shows the comparison and asks for approval. Cancel discards staging and changes nothing.
4. After approval the old session is stopped, held input is released, and pending document requests are invalidated.
5. A journal is written to `.pending/`, staging is renamed to its final path, and the extracted directory is re-hashed file by file against what `PackageReader` validated (and the manifest integrity, if present). Stored hash metadata alone is not trusted. The install ID is checked too.
6. The current version and active Input references are switched in one atomic preference write.
7. The journal is removed. On the next start an interrupted journal is either completed (if the reference was switched and the new package still verifies) or rolled back (remove the new directory and keep the old references).
8. Leftover staging directories are removed on start because approval cannot survive a restart.

There is no non-atomic copy fallback. A failed rename leaves the old version in place.

If the process stops after the reference switch but before an approved saved-data copy, the update is recovered but the copy is not replayed. The old identity keeps its data. The version manager's "Migrate saved data" action performs the copy later as a separate approval.

## 6. Deletion and version management

- **Uninstall**: removes every version of one trust identity and its current reference. Other trust identities with the same Package ID are separate.
- **Delete retained version**: removes one non-current version only.
- **Rollback**: explicitly makes a retained version current.
- **Saved data**: deleted only when the user asks and no version of that identity remains.

Box shows one current version per identity. Retained versions appear in a rollback-only section and in a per-package version manager.

## 7. Box update UI

The native consent dialog shows the package name and icon, current and new versions, Package ID, update kind, signer/signature changes, permission changes, saved-data inheritance, and update/cancel actions. The package cannot render or replace this dialog.

For a trust change, the dialog shows separate controls for approving the new trust identity and for migrating saved data.

## 8. Specification vs Box UI

- **Specification level (Runtime Core)**: identity rules, SemVer ordering, update/trust classification, permission diff, data-inheritance decision, stale-session invalidation.
- **Box-specific**: dialogs, list layout, wording, rollback button, version manager, duplicate cleanup UX.

## 9. Implementation and verification

`docs/10-limitations.md` records that package update/rollback is implemented in W2IN Box v0.1.0-beta.9. Device verification is limited (`docs/21` §21.9; `docs/31` is a checklist, not a result).

Covered by automated tests:

- SemVer parsing, ordering, invalid versions
- Update/trust/permission/data-inheritance assessment
- PackageStore current reference per identity, one visible version, explicit rollback, uninstall vs retained deletion, no promotion after deletion
- Duplicate hashes for the same identity, unsigned install-ID isolation
- Staged commit, failed-commit rollback, journal recovery in both directions, cancel, legacy multi-version migration
- Signed same-key update, signer change, signature removal, unsigned-to-signed
- Invalid signature and integrity mismatch rejection
- Held-input release on session stop

Not yet verified on a device:

- VN/FX with real presets across an update
- Restart after a real update
- WebView storage behaviour across a trust change
- Signed-data migration with a real Input
- UI screenshots for every trust state in Japanese, English and on small screens

## 10. Version types (independent)

| Type | Example | Managed by |
| --- | --- | --- |
| W2IN specification | 1.0 (adopted 2026-12-15) | W2IN specification documents |
| Package specification | `specVersion` 0.1 | W2IN specification |
| Session protocol | `protocolVersion` 1 | W2IN specification |
| Extension | extension version | Future |
| SDK | 0.1 | `sdk/w2in-sdk.js` |
| W2IN Box | **1.0.0** | Android reference implementation |
| Individual Input | e.g. 0.2.1 | Input author |
| WOSP | Draft | Operating policy for the specification |

Proposed long-term model:

- Same signer + same ID keeps the storage namespace.
- A different signer is a different trust identity and requires re-approval.
- A key-rotation document signed by the old key may authorize a new key (proposal). If the old key is lost, explicit user re-approval remains possible.
- No central private-key service.
- Validate the new package before replacing the active one.
- Anti-rollback: warn on older versions and require approval; never silently downgrade.
- Restore the old version if an update fails.

Current state: same-identity in-place updates, per-identity current references, trust-change classification, explicit rollback and retained-version management are implemented in W2IN Box. Key rotation via an old-key-signed document is still a proposal; the current model requires explicit re-approval on a key change.

## 11. Compatibility policy

Summary of `spec/06-compatibility.md`:

- W2IN 1.0 may keep package 0.1 and protocol 1 (MAY).
- A 1.x runtime MUST accept 0.1 / 0.1.x packages at the format/compatibility level.
- v1 message meanings MUST be kept.
- Permission identifiers MUST NOT be removed in 1.x; deprecate first.
- Unknown messages are rejected, but capability-gated additions are MAY.
- Accepting a 0.1 package does not bypass signature, permission, approval, size or range checks.
- Breaking changes require a major version and a migration note.
- Deprecated features stay available in 1.x and are removed in the next major.
- Optional fields are not automatically backward compatible. Check reader behaviour for unknown fields.

## Read next

- [Integrity and signing](Integrity-and-Signing-EN)
- [Package format](Package-Format-EN)
- [W2IN Box](W2IN-Box-EN)
- [FAQ](FAQ-EN)
