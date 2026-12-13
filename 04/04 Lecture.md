```
/ 
├── etc/ system and application configuration
├── home/ regular users' home directories
├── root/ root's home directory
├── usr/ most installed programs, libraries, and shared data
├── var/ changing data: logs, caches, queues, databases
├── tmp/ temporary files
├── run/ runtime state since boot
├── dev/ device files; dev/shm is shared-memory tmpfs
├── proc/ process and kernel information supplied by the kernel
└── sys/ hardware and kernel subsystem information supplied by the kernel
```


## `/etc/profile vs .profile`

**`/etc/profile`** is the system-wide configuration file applied to **all users** when they start a login shell, whereas **`~/.profile`** is a personal configuration file located inside an individual user's home directory that applies **only to that specific user** and can override the system defaults.