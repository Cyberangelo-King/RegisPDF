# RegisPDF

A privacy-oriented PDF workspace focused on document productivity, signing workflows and local-first processing.

## Product thesis

PDF software should not force ordinary documents through a remote processing pipeline when the operation can safely happen on the user's device. RegisPDF explores that local-first model while treating document integrity and signing as first-class concerns.

## Product pillars
- Local-first document operations
- Clear document state and provenance
- Signing and approval workflows
- Metadata and document inspection
- Privacy-conscious defaults
- Explicit security boundaries

## Engineering standard
Security claims must correspond to implemented controls. High-security, biometric-signing, encryption, tamper-evidence and hardware-backed guarantees are only product claims when the underlying platform and implementation can demonstrate them.

## Development path
Research → threat model → document model → interaction design → secure implementation → adversarial testing → release evidence.

## Status
Active concept/product line. The next milestone is a verifiable MVP with a narrow set of operations, strong file-integrity handling and documented security guarantees.