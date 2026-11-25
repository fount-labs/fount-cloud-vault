# fount-cloud-vault

The Tinfoil config for Fount Cloud's vault pair, `cloud-vault-a` and `cloud-vault-b`. They run the
[fount-mail-vault](https://github.com/fount-labs/fount-mail-vault) image in `COORDINATOR_MODE`
and hold the production coordinator's keyset (its wrapping key), the backup bucket's credentials,
the generation keyset and the rollback counter's register. They hand the keyset only to an
attested release of [fount-cloud](https://github.com/fount-labs/fount-cloud) at or above
`EDGE_MIN_TAG`, and take peers only from this repo's own releases (`VAULT_REPO`), so the mail
pair's and the Cloud pair's keys never mix.

This repo holds no code. `tinfoil-config.yml` is fount-mail-vault's `cloud/tinfoil-config.yml`
(at `d36b043`), released from the root here. The image is built by fount-mail-vault's
**Build Image** workflow (reproducible, `scripts/build-image.sh`) and pinned by digest.

**Draft.** Every value not known yet is a `TODO(G)`, and the release check refuses a tag while
any is left. The runbook is fount `docs/features/fount-fleet/g-production-runbook.md`, step 4.

## Values

| Value | Here | From |
|---|---|---|
| Image | `TODO(G)` | fount-mail-vault Build Image from `main` (`d36b043` or later, with `COORDINATOR_MODE`); step 4.2 |
| `VAULT_REPO` | `fount-labs/fount-cloud-vault` | This repo |
| `EDGE_REPO` | `fount-labs/fount-cloud` | The prod coordinator's config repo; step 0 |
| `EDGE_MIN_TAG` | `v0.1.0` | fount-cloud's first release; raise to retire old coordinator releases |
| `KEYSET_COMMITMENT` | `""` | Empty in `v0.1.0`, the generating release; `v0.1.1` sets it from `/generate` (step 4.6) |
| `SEND_KEYSET_COMMITMENT` | `""` | The Cloud pair holds no send keyset |
| `VAULT_PEERS` | `cloud-vault-a…,cloud-vault-b…` | Step 0 |
| `RECOVERY_RECIPIENTS`, `RECOVERY_THRESHOLD` | the mail pair's two age keys, 1 | Unchanged from `cloud/tinfoil-config.yml` |
| `OPERATOR_KEY` | the mail pair's | Unchanged; signs `vaultctl import-s3` (step 4.9) |
| `COORDINATOR_MODE` | `1` | Generations and the counter |
| `GENERATION_AUTHORITY_KEY` | `""` | Empty in `v0.1.0` and `v0.1.1`; `v0.1.2` sets it from `/generate-generation` (steps 4.7–4.8) |
| `GENERATION_FLOOR` | `106` | coordinator-a's `/status .mail.generation` (6, 2026-11-25 00:11 UTC) + 100; step 4.3 |
| `COUNT_FLOOR` | `0` | A first register; no backup exists yet |

## Releasing

1. Run fount-mail-vault's **Build Image** from `main`, pin the digest it reports here, and replace
   the `TODO(G)`.
2. An org admin pushes `v0.1.0`; **Tinfoil Release** checks the tag is on `main` and no
   `PLACEHOLDER` or `TODO(G)` is left, measures, attests, publishes and marks it latest.
3. `v0.1.1` sets `KEYSET_COMMITMENT`, `v0.1.2` sets `GENERATION_AUTHORITY_KEY` (runbook 4.4–4.8).

Only org admins can create `v*` tags, and none can be moved or deleted (`docs/RULESETS.md`).
Whoever can release here can get the keys from the vaults, so the tag push is the approval.
Touch one vault at a time and wait for equal register heads before the other.
