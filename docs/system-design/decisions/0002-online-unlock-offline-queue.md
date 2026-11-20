# ADR-0002 — Unlock the encrypted queue through online login

Status: accepted by the project author, 18 November 2026. The [detailed key protocol](../technical-design.md#local-key-protocol) is now specified; implementation and security verification remain pending.

Pending reports and photos must remain encrypted after logout or restart, without becoming readable by another account. Use account-specific data keys protected by server-held wrapping keys. Reopening the queue after logout/restart requires authenticated online login. An already unlocked session may continue supported queue operations during connectivity loss.

Keeping a plaintext decryption key in browser storage would violate the selected access separation. Independent unlock after an offline restart would need another local credential and recovery model. The author chose online reopening rather than adding that model to this release.

## Consequences

- Logout clears memory keys and non-queue caches while retaining pending ciphertext. Offline restart cannot unlock previous entries.
- Password reset preserves data-key recovery. Versioned wrapping, fresh nonces, rotation, backup and inactive-account recovery follow the linked protocol.
- Sending always uses the original account and current server authorization. Authentication/authorization failure retains pending content; it never transfers it to another actor.
- Authorized reactivation lets the original owner review and retry. Admin does not impersonate the owner.
- Encryption at rest does not protect plaintext from malicious code running inside an unlocked session or a compromised endpoint. Browser eviction, cleared site data, quota failure and device loss remain external durability limits.[^1]

Read the [offline flow](../technical-design.md#offline-queue-and-complete-uploads), [invariants](../domains/invariants.md), and this ADR when changing logout/restart behavior, key recovery, or local threats. Documented design is not successful implementation evidence.

[^1]: MDN. “Storage quotas and eviction criteria.” https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria
