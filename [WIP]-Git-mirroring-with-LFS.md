This guide will show you how to set up a Git server for mirroring that supports Git LFS. There are two steps:
1. Set up Git server for mirroring
2. Set up `git-lfs-server`

# Requirements

- `git >= 1.8.2`
- `git-lfs >= 3.1.2` ([PackageCloud](https://packagecloud.io/github/git-lfs/install))
- `dart >= 2.16.2` ([Dart SDK](https://dart.dev/get-dart))

# Set up Git server
Refer [Pro Git, 4.4 Git on the Server - Setting Up the Server](https://git-scm.com/book/en/v2/Git-on-the-Server-Setting-Up-the-Server).

# Set up `git-lfs-server`
Assumed that Dart SDK is available for user `git` at `/home/git/dartsdk`, execute the following commands as administrator:
```
admin$ sudo usermod --shell /bin/bash git
admin$ sudo su git
git$ mkdir -p /home/git/git-shell-commands
git$ ln -s /home/git/dartsdk/bin/dart /home/git/git-shell-commands/dart
git$ su git -c 'dart pub global activate --source git https://github.com/khoa-io/git-lfs-server.git'
git$ ln -s /home/git/.pub-cache/bin/git-lfs-authenticate /home/git/git-shell-commands/git-lfs-authenticate
admin$ sudo usermod --shell /usr/bin/git-shell
```

You need to add Dart [system cache](https://dart.dev/tools/pub/glossary#system-cache) `bin` directory to your `PATH`.
Before you do that.

With , first, get the source and activate it:
```sh
dart 
```

```sh
git clone --mirror https://github.com/khoa-io/git-lfs-sample-repo.git  /srv/git/github.com/khoa-io/git-lfs-sample-repo.git
git --git-dir=/srv/git/github.com/khoa-io/git-lfs-sample-repo.git lfs fetch --all
```