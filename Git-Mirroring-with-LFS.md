# Overview

There are some important reasons to set up a Git server for mirroring with LFS-enabled:
- To save bandwidth on the connection to the remote server, especially if the repositories are big.
- Team members don't have access to the remote server, but your Git server can.
- Simple setup.

This implementation has some limitations:
- It doesn't fetch latest LFS contents. You need to do it manually, or use your script.
- It doesn't push LFS contents to remote server, nor allow local git users push to it.

This guide will show you how to set up a Git server for mirroring that supports Git LFS. There are two steps:
1. Set up Git Server for mirroring
2. Set up LFS Server

> **Note** Distinguish _user `git`_ (a Linux user account for this setup), and _\[local\] git users_ (team members who use the Git Mirroring Server).

# Requirements

- `git >= 1.8.2`: [Git - Downloads](https://git-scm.com/download).
- `git-lfs >= 3.1.2`: [github/git-lfs - Installation - PackageCloud](https://packagecloud.io/github/git-lfs/install).
- `dart >= 2.16.2`: [Dart SDK](https://dart.dev/get-dart) (a zip file of Dart SDK is preferred, so you can extract it to `$DART_SDK_HOME`).

# Set up Git Server

Refer [Pro Git, 4.4 Git on the Server - Setting Up the Server](https://git-scm.com/book/en/v2/Git-on-the-Server-Setting-Up-the-Server) to set up the Git Server.

Assumed that your Git Server is available at `git@GIT_SERVER`, set up the mirroring repositories (or just _mirror(s)_), i.e. `git clone --mirror REMOTE_URL LOCAL_MIRROR`. For example:
```bash
git clone --mirror https://github.com/khoa-io/git-lfs-sample-repo.git /srv/git/github.com/khoa-io/git-lfs-sample-repo.git
git --git-dir=/srv/git/github.com/khoa-io/git-lfs-sample-repo.git lfs fetch --all
```
You can also allow git users to do the `git clone`, `git fetch`, `git lfs fetch`. We'll discuss about that possibility later.

To proceed the next steps in this guide, you must temporarily use different shell rather than `git-shell`, a shell allows you to execute commands, like `bash`, or `zsh`. With your administrator account, run `sudo usermod --shell /bin/bash git`. We'll switch back to `git-shell` when everything is set up in its place.

# Set up LFS Server

Assumed that Dart SDK is available for user `git` at `$DART_SDK_HOME`. 

Log in as user `git`: `ssh git@GIT_SERVER`. Run the following commands to install `git-lfs-server` from source:
```bash
git clone https://github.com/khoa-io/git-lfs-server.git git-lfs-server
cd git-lfs-server

$DART_SDK_HOME/bin/dart pub global activate --source path .
# Ignore the warnings says 'Warning: Pub installs executables into $HOME/.pub-cache/bin, which is not on your path.'

# Compile git-lfs-authenticate and make it available to git users:
mkdir -p /home/git/git-shell-commands
$DART_SDK_HOME/bin/dart compile exe bin/git_lfs_authenticate.dart --output /home/git/git-shell-commands/git-lfs-authenticate
```

After this, you have command `git-lfs-authenticate` available at `/home/git/git-shell-commands/git-lfs-authenticate` for git users.

For more information about `dart pub global`, please refer [`dart pub global`](https://dart.dev/tools/pub/cmd/pub-global).
For `dart compile`, please refer [`dart compile`](https://dart.dev/tools/dart-compile).

There's a convenient script to install `git-lfs-server` as a service for user `git`. You need to set 3 required environment variables:
```bash
export GIT_LFS_SERVER_URL="YOUR_SERVER_URL" # Example: "https://localhost:8080"
export GIT_LFS_SERVER_CERT= "YOUR_CERT_FILE" # Example "${HOME}/certificates/mine.crt"
export GIT_LFS_SERVER_KEY="YOUR_KEY_FILE" # Example "${HOME}/certificates/mine.key"
```
Because Git LFS requires HTTPS to work, you need to set `GIT_LFS_SERVER_URL` a HTTPS URL. For creating `.cert` and `.key` file, refer [Step 2 – Creating the SSL Certificate](https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-20-04#step-2-creating-the-ssl-certificate). You also need to create a `.pem` file from your `.cert`: `sudo openssl x509 -in YOUR_CERT_FILE -out YOUR_PEM_FILE`. Make sure the files `.cert`, `.key` and `.pem` are accessible to user `git`, i.e. `sudo chown git:git YOUR_CERT_FILE YOUR_KEY_FILE YOUR_PEM_FILE`.
If you wish to see more verbose logs, set `GIT_LFS_SERVER_TRACE=1`.
Now, with the environment variables are set for the current shell session (you don't need to export them in your `.bashrc` or `.zshrc`), you can run the command to install the service:
```bash
$ ${DART_SDK_HOME}/bin/dart pub global run git_lfs_server:git_lfs_server_install
Building package executable... (15.6s)
Built git_lfs_server:git_lfs_server_install.
Installed git-lfs-server agent at /home/git/.config/systemd/user/git-lfs-server.service.
```

Start `git-lfs-server` for the first time:
- Linux with [systemd](https://www.freedesktop.org/wiki/Software/systemd/)
```bash
systemctl --user daemon-reload
systemctl --user start git-lfs-server
systemctl --user status git-lfs-server --no-pager
journalctl --user-unit=git-lfs-server --no-pager
```
- macOS with [launchd](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/Introduction.html#//apple_ref/doc/uid/10000172i-SW1-SW1):
```zsh
launchctl remove com.khoa-io.git-lfs-server-agent
launchctl load ${HOME}/Library/LaunchAgents/com.khoa-io.git-lfs-server-agent.plist
launchctl start com.khoa-io.git-lfs-server-agent
launchctl list com.khoa-io.git-lfs-server-agent
cat ${HOME}/Library/Logs/com.khoa-io.git-lfs-server-agent.log
```

Because we are setting up a Git server for mirroring, you need to make command `git` and `git-lfs` accessible to git users as well:
```bash
ln -s `which git` /home/git/git-shell-commands/
ln -s `which git-lfs` /home/git/git-shell-commands/
```
You should create `help` script at `/home/git/git-shell-commands/help`, which provides git users some hints:
```bash
echo "Welcome to Git Mirroring Server with LFS-enabled!"
echo "You need to tweak your '~/.gitconfig': 'git config --global url.ssh://git@GIT_SERVER/srv/git/github.com.insteadOf ssh://git@github.com'"
echo "You are allowed to do 'git clone', 'git fetch' and 'git lfs fetch' on the server, if the repo you're looking for doesn't exist, or it's oudated. For example:"
echo "$ ssh git@GIT_SERVER"
echo "git> git clone --mirror https://github.com/khoa-io/git-lfs-sample-repo.git  /srv/git/github.com/khoa-io/git-lfs-sample-repo.git"
echo "git> git --git-dir=/srv/git/github.com/khoa-io/git-lfs-sample-repo.git fetch --all"
echo "git> git --git-dir=/srv/git/github.com/khoa-io/git-lfs-sample-repo.git lfs fetch --all"
```
Make sure `help` is executable: `chmod a+x /home/git/git-shell-commands/help`.

Don't forget to switch user `git`'s shell back to `git-shell`. Using an administrator account, run `sudo usermod --shell /usr/bin/git-shell git`.

Now that `git-lfs-server` is installed and started, it's time to test it with a simple use-case:

# Git Mirroring with LFS

If you haven't cloned the [sample LFS repo](https://github.com/khoa-io/git-lfs-sample-repo.git), now you can do it as a git user:
```sh
$ ssh git@GIT_SERVER
git> help
git> git clone --mirror https://github.com/khoa-io/git-lfs-sample-repo.git  /srv/git/github.com/khoa-io/git-lfs-sample-repo.git
git> git --git-dir=/srv/git/github.com/khoa-io/git-lfs-sample-repo.git lfs fetch --all
```
If the repo is up-to-date, you can tweak your `~/.gitconfig` to use the mirror(s) instead of GitHub:
```sh
git config --global url.ssh://git@GIT_SERVER/srv/git/github.com.insteadOf ssh://git@github.com
git config --global http."YOUR_SERVER_URL.sslverify" false
```
Please read [`url.<base>.insteadOf` - Git Docs](https://git-scm.com/docs/git-config#Documentation/git-config.txt-urlltbasegtinsteadOf).
Now, to check that your configure is correct, run:
```sh
GIT_TRACE=1 GIT_TRANSFER_TRACE=true GIT_CURL_VERBOSE=true git clone git@github.com/khoa-io/git-lfs-sample-repo.git
```
Git should go get the repo at `ssh://git@GIT_SERVER/srv/git/github.com/khoa-io/git-lfs-sample-repo.git` instead of `ssh://git@github.com/khoa-io/git-lfs-sample-repo.git`.

That's it!