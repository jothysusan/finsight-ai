# Security guidelines

Public repository: never commit real financial records, private keys, signing credentials, service accounts, AI provider secrets or production credentials. Ignore rules are defense in depth, not a guarantee; inspect staged changes. Keep .fvmrc and pubspec.lock tracked. Review broad key patterns if legitimate public certificates need tracking.

## Environments and credentials
Separate development, QA and production projects/configuration; use fake data in tests. Firebase client configuration is not equivalent to privileged Admin SDK credentials; enforce server rules and restrict API usage. Bundled Dart defines and environment files are not secret storage. Store backend secrets in managed secret storage; use protected CI credentials, least privilege and short-lived credentials where practical. Never embed AI provider keys in Flutter.

## Data protection
Authenticate requests, enforce UID isolation and server authorization, deny unauthorized access, minimize data and sensitive logging, define retention/deletion before relevant features. Obtain AI consent and send only necessary data through authenticated backend; rate limit and validate requests. Review local storage encryption before storing sensitive records offline.

## Repository and CI
Enable available GitHub secret scanning, push protection and dependency alerts; add Gitleaks in CI, use minimum workflow permissions and review/pin third-party actions. Review signing credentials and release environments before distribution. These settings and checks are planned, not yet verified.

## Accidental exposure
Immediately revoke/rotate affected credentials, assess access and logs, notify relevant owners, remove exposed material from current files and coordinate history cleanup if necessary. Treat public history, forks and caches as potentially exposed. Verify remediation and document incident without reproducing secrets. Do not rely on deleting a file or adding it to .gitignore.
