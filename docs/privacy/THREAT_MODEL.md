# Privacy threat model

Obscura handles synthetic profiles in a single-host Compose environment. Treat them as personal data throughout the demo. The model covers external clients, compromised credentials, stale or duplicated work, storage-only exposure, and interrupted deletion or restore. Application processes with legitimate decryption access and operators who control the host remain privileged trust assumptions.

## Assets and trust boundaries

| Boundary | Data and controls |
|---|---|
| Client to public HTTP | Signed public identity and authorized profile operations. Bind local ports to loopback. Plaintext HTTP here assumes a trusted development host. Credentials and response data need TLS in remote deployments. |
| Service RPC and broker | Use authenticated service-to-service channels and per-operation roles. Profiles cross only the restricted gRPC paths needed for current decisions or minimized snapshots. Broker messages hold versioned routing metadata and may still be linkable. |
| Service to database | Separate credentials and ownership. Command stores encrypted profile fields. Query stores encrypted contact and minimized analytics views. Privacy stores consent, policy and encrypted token mappings. Lifecycle holds workflow metadata. |
| Key material | Separate KEKs mounted as restricted files outside SQL. The development signer and local service CA use separate development credentials. Plaintext and unwrapped DEKs are transient process memory. |
| Operations, telemetry and backups | Logs/traces carry allowlisted operation metadata. Metrics use bounded labels. Backup media, WAL and broker snapshots can retain ciphertext and metadata. Protect access and restore procedures. |

## Threats and residual exposure

| Threat | Design control | Residual exposure and check |
|---|---|---|
| Spoofing or overbroad authority | Verify JWT and internal peer identity. Bind purposes to principals. Authorize current scope, grant, lifecycle and applicable policy/consent at the owning services. | Stolen valid credentials and a compromised privileged process retain their effective access. Exercise forged identities, cross-purpose calls and unauthorized status retrieval. |
| Data tampering or storage disclosure | AES-256-GCM with authenticated context, separate KEKs and encrypted SQL binds. | Storage still exposes row counts, routing IDs and relationship/timing metadata. Verify ciphertext, key isolation, restart, tampering and field/subject substitution. |
| Linkability and singling out | Minimized projections and random scoped tokens. | Stable tokens, generalized demographics and external information can enable linkage. Verify that tokens differ across scopes and analytics receives only the approved fields. |
| Stale authorization | Authoritative checks before decryption, with final checks before disclosure where practical. Deny when checks are unavailable. | A request whose relevant checks finished before a conflicting commit may overlap and finish. Test requests that check after grant/consent revocation or pending deletion. |
| Data in operational surfaces | Restrict broker access; allowlist telemetry and sanitize errors and quarantine records. | Correlation metadata can still be linkable. Scan test diagnostics, SQL binds, broker messages and enabled traces for synthetic canaries. |
| Replay and partial erasure | Durable inboxes, monotonic versions, local state locks and tombstones, leased workflow steps. | Restoration can resurrect rows if it rolls back fencing state. Exercise reordered work, erase races, restart and quiesced restore reconciliation. |
| Dependency outage or resource exhaustion | Bound requests, deadlines, pools, batches and retries. Keep unresolved work visible. | Authority outages can prevent disclosure or writes. Test broker interruption and Privacy outage during erasure with durable restart. |
| Downstream disclosure | Apply current purpose and consent before disclosure. Bound and audit secondary releases. | A consumer may keep prior copies. Generalized releases can reveal attributes through repeated requests and auxiliary information. |

## Encryption invariants

- Use standard-library AES-256-GCM for fields and wrapping, with fresh random 96-bit nonces. Canonicalize AAD with unambiguous encoding of format, store/scope, subject, field, and DEK context. Bind wraps to a distinct wrapping domain and KEK version. A field's AAD stays valid across KEK rewrap. [Go cipher reference](https://pkg.go.dev/crypto/cipher#NewGCMWithRandomNonce)
- Use a fresh 256-bit DEK for each Command or Query encrypted row rewrite, with a small fixed number of field encryptions per DEK and fresh keys on retry. Privacy uses a fresh DEK for each scope's inserted token. Preserve random-nonce usage headroom for store KEKs with a planned cap of 2^24 wraps per KEK version. Reserve usage in a committed atomic counter transaction before wrapping across replicas and burn abandoned reservations. If a budget is unavailable, fail the encrypted write and require operator action to restore key service or switch to a configured new KEK version.
- Reject malformed or unknown formats, missing keys and authentication failures. Keep KEKs out of database dumps and generate them outside source control. Preserve key files across routine restarts.
- During restore, freeze consumers, writers and public serving, reconcile deletion evidence from a source that covers post-backup deletions, then rebuild projections as needed. If a restored usage ledger may be older than actual usage, switch writes to a fresh KEK version before serving. Retain read access to needed historical KEKs under the applicable backup policy. Keep the restored instance offline if the deletion evidence required for reconciliation is unavailable.

## Erasure and retention invariants

After the Command transaction commits pending, later normal authorization checks deny the subject, even if the projection still exists. Privacy issuance checks Command and serializes with Privacy erase. Query serializes projection writes with its local erase fence. An in-flight request can race the initial Command transition; each owner removes any earlier committed copies before confirming its local erase. Once the owner's tombstone commits, later stale requests cannot recreate its data. Lifecycle completes after all three confirmations. IDs are never reused.

Prune acknowledged outbox rows and inbox receipts only against the documented replay/redrive window. Retain unresolved deletion requests and steps for recovery. Keep deletion fences through any supported replay and backup-restore horizon, with no automatic marker expiry in the initial design. Set deployment retention windows and operator redrive procedures before claiming end-to-end retention behavior. Live deletion removes wrapped keys and stored attributes but leaves residual linkable status and fencing metadata, potentially decryptable backup copies, and previously disclosed data.
