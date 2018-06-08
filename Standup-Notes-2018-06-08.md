Participants (alphabetical): Conor, Erik, Loic, Mike, Mickael

# Conor

*Yesterday:* Qubes workstation setup. Josh has made great progress on getting staging running in Qubes. Mostly docs-based, very manual. Will finish testing, sit down with Josh to talk cleanup/automation.

*Today:* ^^, will switch to web/infra
    
*Blockers:* None

# Erik

*Yesterday:* Hiring, infra docs, kernel troubleshooting PR

*Today:* Address PR comments, non-SD work
    
*Blockers:* None

# Loic

Just reviewed Erik's doc PR

# Mike

*Yesterday:* Got a PR in for removal of 2FA on console. Mickael added some comments.

*Today:* ^^ Will fix. Will punt until Monday
    
*Blockers:* None

# Mickael

*Yesterday:* Did some SD review - docs PR and Mike's TOTP. Pushed threat model docs for Qubes workstation. Expecting to speak with Josh soon.

*Today:* ^^
    
*Blockers:* None

# Extended discussion

- Kill2FA rollout, implications for kernel troubleshooting. We can assume it'll be removed in postinst, so should remove 2FA docs, but still offer single user mode instructions in case folks don't have access to their admin password (normal login is via SSH passphrase).