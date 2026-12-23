# Existing Solutions

## policy enforcement layer

### `gittuf`



## signing

### `sigsign`

Relies on OAuth/OIDC integration with Big Tech. More painful and dependent setup.

## AI discovered provenance

Every one of those tools assumes an honest, cooperative developer who keeps IDE hooks turned on and does not strip commit trailers. If a malicious actor spins up 200 throwaway GitHub accounts (or disables IDE hooks), Repowise and Git AI have zero cryptographic way to distinguish a real human from an automated Sybil farm.

### cdxgen - AI_PROVENANCE

Unlike heuristic provenance scanners such as OWASP cdxgen (AI_PROVENANCE), which infer authorship from easily stripped commit trailers (Co-authored-by), config files, or bot account names, git-zk provides cryptographic, Sybil-resistant proof of personhood rooted in sovereign eIDAS PKI. While heuristic SBOM tools rely on voluntary developer disclosure for compliance auditing, git-zk enforces verifiable human accountability against adversarial bot farms and sockpuppet maintainers without leaking contributor identity.

#### Other cdxgen-Like Tools (And Their Shared Blind Spot)

Recent tools in this space all rely on voluntary cooperative metadata rather than cryptographic proof:
- Git AI: Attaches refs/notes/ai metadata to commits via IDE extensions (Cursor, Claude Code, Copilot) to track which lines came from which AI prompt.  


