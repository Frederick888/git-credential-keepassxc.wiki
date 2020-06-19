WIP

# Security concerns

After being associated with a database, [keepassxc-protocol](https://github.com/keepassxreboot/keepassxc-browser/blob/develop/keepassxc-protocol.md) clients use a public key onwards to authenticate itself against KeePassXC. However most of the clients, including `git-credential-keepassxc` and the compatible browsers of [keepassxc-browser](https://github.com/keepassxreboot/keepassxc-browser), store the keys in plaintext.

Hence a malicious program can potentially extract the keys from the configuration file then send credential requests to KeePassXC. Although this is unlikely to happen and in which case the user has obviously got some more serious security issues to take care of in the first place, it could be particularly dangerous if a user has allowed any client to retrieve credentials without confirmation.

# Mitigation

Note that some of the techniques mentioned here are Linux-specific.

## Using a hardware token to encrypt the configuration file

Best practice:

1. Configuration file encryption and [`strict-caller`](../#optional-features) feature
0. Disabling [dumpable](https://www.man7.org/linux/man-pages/man2/prctl.2.html)/[ptrace](https://www.man7.org/linux/man-pages/man2/ptrace.2.html) (only implemented for Linux at the time of writing, and by the way many distros nowadays enable Yama LSM by default)
0. Kernel lockdown