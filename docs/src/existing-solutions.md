# Existing Solutions

# cdxgen - AI_PROVENANCE

Unlike heuristic provenance scanners such as OWASP cdxgen (AI_PROVENANCE), which infer authorship from easily stripped commit trailers (Co-authored-by), config files, or bot account names, git-zk provides cryptographic, Sybil-resistant proof of personhood rooted in sovereign eIDAS PKI. While heuristic SBOM tools rely on voluntary developer disclosure for compliance auditing, git-zk enforces verifiable human accountability against adversarial bot farms and sockpuppet maintainers without leaking contributor identity.

# Other cdxgen-Like Tools (And Their Shared Blind Spot)

Recent tools in this space all rely on voluntary cooperative metadata rather than cryptographic proof:  
• Repowise: Scans Git history for bot accounts (copilot-swe-agent[bot]), commit trailers (Co-authored-by), and opt-in IDE hooks (.repowise/attribution/events.jsonl) to label commits agent, human_attested, or unknown.  
• Git AI: Attaches refs/notes/ai metadata to commits via IDE extensions (Cursor, Claude Code, Copilot) to track which lines came from which AI prompt.  
• Agent Trace (.agent-trace/traces.jsonl) / Trussed: Records model versions and IDE session IDs alongside commits for enterprise compliance and license audits.  
Why none of them compete with git-zk:  
Every one of those tools assumes an honest, cooperative developer who keeps IDE hooks turned on and does not strip commit trailers. If a malicious actor spins up 200 throwaway GitHub accounts (or disables IDE hooks), Repowise and Git AI have zero cryptographic way to distinguish a real human from an automated Sybil farm.


