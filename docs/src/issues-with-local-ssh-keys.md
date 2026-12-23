# Issues with local SSH keys

## SSH agent on Windows has it's own troubles
- TOFU is not per login session - which is nightmare if `ssh-agent` service is enabled and persists reboots
- lateral movement across multiple environments, potentially privileged by default (ssh key bound to remote root accounts)
- sign multiple different repos hosted on multiple different platforms (GitHub, GitLab, Codeberg, SourceHut, ...)

## Keylogging software
- even if `ssh-agent` setup is not abused, victim can get infected with malware and keylogging software
- agents can obtain their passwords and impersonate them

## Why not just use ssh with YubiKey alone?
- it does not stop Sybil attacks
- Anyone can walk into a store or buy online 50 YubiKeys, generate 50 ed25519-sk keys, and create 50 "independent" sockpuppet maintainer accounts—or even wire a servo motor to press the touch sensor automatically

