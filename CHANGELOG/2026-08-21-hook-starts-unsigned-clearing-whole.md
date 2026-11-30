**The hook starts unsigned by clearing the whole signing config**
([#101](https://github.com/toumix/desire/pull/101), closes
[#99](https://github.com/toumix/desire/issues/99)) — `session-start.sh` unsets `commit.gpgsign`,
`user.signingkey`, `gpg.format` and `gpg.ssh.program`, not `commit.gpgsign` alone, and pins
`gpg.ssh.program` to `ssh-keygen` when signing turns on, overriding the environment's own.
Amends the entry below, same day.
