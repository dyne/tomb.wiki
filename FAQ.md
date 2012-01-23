## General
### Oh my god, there is no gui!
Nope, sorry, not yet. We're working on it

## Troubleshooting
### using tombs over sshfs doesn't seem to work
You need to add `-o allow_root` to sshfs command line. something like
`sshfs -o allow_root user@host:p/a/th /mount/point`