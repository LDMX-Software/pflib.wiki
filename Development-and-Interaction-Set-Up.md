Since the ZCU is low powered, I don't want to be doing things that are unnecessary there (because its slow and I'm worried about disk space). For this reason, I do all of my analysis are large-scale refactoring on a different computer - called `dev` in these notes. I will refer to the ZCU102 connected to the HGCROC as `zcu` in these notes.

In order to make this interaction more seamless, I use [ProxyJump](https://manpages.debian.org/bookworm/openssh-client/ssh_config.5.en.html#ProxyJump) to make sure I can SSH directly to `zcu` from `dev`.

The relevant parts of my SSH config on `dev` are
```
# file: dev:~/.ssh/config
# central computer in our lab, need to get there first
Host cmslab1
  HostName cmslab1.spa.umn.edu
  ProxyJump spa-ssh-01.spa.umn.edu # SSH entrypoint node

Host zcu
  User eichl008
  ProxyJump cmslab1
  HostName zcu102-ldmx

Match host *.spa.umn.edu
  User eichl008
```
and I needed to copy my public key ID to _both_ `cmslab1` and `zcu` (e.g. using `ssh-copy-id`):
```sh
# on dev machine
ssh-copy-id cmslab1
ssh-copy-id zcu
```

Now that I can `ssh zcu` from `dev` without multiple password typings, its easier to copy files between them.
Specifically, I usually put the data files produced by runs of `pftool` into `pflib/data` and so I mount this directory into `dev` so I can get immediate access.
```
# in pflib on dev
sshfs zcu:pflib/data data
```
It is important to unmount this directory after you are done with your work.
```
fusermount -u data
```
If you don't like SSHFS or its not as responsive due to network limitations, you can also `rsync`.
```
rsync -avmu zcu:pflib/data/ data/
```