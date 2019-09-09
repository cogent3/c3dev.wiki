## Using abbreviations

The command set for mercurial is similar to that for git, with some noticeable differences.

You can use shortened versions of commands and, if the short version is unique, mercurial will execute it. Otherwise, it lists the commands closest to what you entered.

```
$ hg st  # same as hg status
$ hg com  # same as hg commit
$ hg man  # same as hg manifest, which shows all files tracked by mercurial
```

## Setting aliases

You can do that by editing the `~/.hgrc` file (see [[Configuring Mercurial]]).

## Looking at revision history

Mercurial uses python style slice syntax. If you want to look at all commits since the second-last commit, showing the verbose log messages and patches:

```
$ hg log -vpr -2:
```

## Configuring the paths for a specific repo

There is a `hgrc` file within each repository, located at `.hg/hgrc`. You can make repository specific settings there. For instance, if you have multiple locations that you push a repository to:

```
[paths]
default = ssh://hg@bitbucket.org/huttleylab/somerepo
gdu = ssh://ggdu:22/repos/somerepo
```

## Pulling/Pushing patches

I'm assuming you've used my hgrc, if not look at [[Configuring Mercurial]].

## Pull -- there's a gotcha!

Do this `hg pull -u`. If you omit the `-u` (just doing `hg pull`) you will need to also do `hg up`.

An alternate is `hg fetch` (or `hg fe`), which does the pull/update together.

## Rebasing

If your repo is behind the Bitbucket version, you'll need to do a pull. I suggest the following

```
$ hg pull --rebase
```
So long as there are no conflicts, that will work seamlessly. Otherwise, you will be forced into merging and dealing with the conflicts.

### Push

**Before you do this!** Be sure you've done a pull first. Bitbucket will not let you create multiple heads.

```
$ hg push
```

## Using mercurial queues

I do this, a lot, when I'm addressing numerous items in the same code base.

The mercurial shelve command is similar, apparently, but I'm used to working with queues so what follows are the basic commands.

Each queue is stored under `.hg/patches/`. The name of the queue is the file name. The order of queues is specified in `.hg/patches/series`. You can change the order, or any patch, by explicitly editing the files in the `patches` directory. (Just be sure the queue(s) are not active!)

### Initialising queues for a repo

```
$ cd <to repo>
$ hg qinit
```

### Create a queue entry

Edit some files, and store the changes in a queue called `new_feature`.

```
$ hg qnew -m 'ENH: some new feature' new_feature
```

Edit the files again and refresh the queue.

You can create queues on top of existing queues by just using the `qnew` subcommand. Any edits in the working directly are automatically added to the queue.

```
$ hg qrefresh
```

### Navigating the queues

get back to the earlier repo state

```
$ hg qpop  # -a ## if you add that to the command, all queues are popped
```

Going to the next queue

```
$ hg qpush  # -a ## all queues
```