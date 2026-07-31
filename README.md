## Setup git on WSL

First install and login to gh

`~/.gitconfig`

```ini
[commit]
	gpgsign = true
[user]
	signingkey = 
	name = 
	email = 
[credential "https://github.com"]
	helper = 
	helper = !/usr/bin/gh auth git-credential
[credential "https://gist.github.com"]
	helper = 
	helper = !/usr/bin/gh auth git-credential
```

`~/.gnupg/gpg-agent.conf`

```conf
default-cache-ttl 34560000
max-cache-ttl 34560000
pinentry-program "/mnt/c/Program Files/Git/usr/bin/pinentry.exe"
```
