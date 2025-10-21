## Setup git on windows

## Setup git on WSL

`~/.gitconfig`

```ini
[commit]
	; gpgsign = true
[user]
	; signingkey =
	name =
	email =
[credential]
	helper = "/mnt/c/Program\\ Files/Git/mingw64/bin/git-credential-manager.exe"

```

## For gpg agent

Install [GPG4Win](https://www.gpg4win.org/get-gpg4win.html).

`~/.gpg-agent.conf`

```conf
default-cache-ttl 34560000
max-cache-ttl 34560000
pinentry-program "/mnt/c/Program Files (x86)/GnuPG/bin/pinentry-basic.exe"
```
