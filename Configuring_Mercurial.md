You may want to specify the editor you use to compose your commit messages. If that's the case, edit your `~/.bashrc` or `~/.bash_profile` to something like the following.

```
export EDITOR="$HOME/bin/mate -w"
```

for TextMate (macOS only). Pick your favourite editor.

You configure account wide mercurial's behaviour using the `~/.hgrc`. Below is what mine looks like.

```
[ui]
username = Your Name <youremail@address.com>
interface = curses

[alias]
qchdiff = chdiff -r -2
qstatus = status --rev -2:.
kom = commit -i

[extensions]
shelve=
hgext.hbisect=
hgext.fetch=
hgext.convert=
hgext.mq=
transplant=
rebase=
hgext.graphlog=
color=
hgext.bookmarks =

[mq]
secret=true

[extdiff]
cmd.chdiff =
opts.chdiff = --wait

[hooks]
# Prevent "hg pull" if MQ patches are applied.
prechangegroup.mq-no-pull = ! hg qtop > /dev/null 2>&1
# Prevent "hg push" if MQ patches are applied.
preoutgoing.mq-no-push = ! hg qtop > /dev/null 2>&1
```