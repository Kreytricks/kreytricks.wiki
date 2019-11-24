This is stub documentation, feel free to contribute

---

This documentation is made for testers as a reference on getting the required commit for testing.


## References
These are references used in this wikipage

#### What is git?
Software created by Linus Torvalds used to manage repositories of software

#### What are commits
Commits are used for indexing of file changes where each commit is assigned to a branch

#### What are branches
Branches are used as a collection of commits for example git directory with any file

We can assign this to a branch named 'master' and from there making a sub-branches using `git checkout -b sub-branch`

if anything changes in branch named master the change will be present in sub-branch as well, but if sub-branch changes the change won't be available in master unless it is pushed in.

#### What is cherry-picking
Cherry-picking is used to work with commits from any branch

#### What is cloning
Cloning is basically downloading repository's content in your local system for git to work with

#### What is git-url
kreytricks-defined definition for hyperlinks used by git

## Preparation

### GIT
You are going to need `git` (https://git-scm.com/) which should be available on all linux distributions since that is used for repository management

##### References for package managers:
- apt-based systems: `apt install git`
- pacman-based systems: `pacman -Suy git`
- portage-based: `emerge git`

##### Identify yourself for git
```sh
# Set your name used by git on John Doe
git config --global user.name  "John Doe"
# Set your email used by git on johndoe@example.com
git config --global user.email "johndoe@example.com"
```

##### Configure SSH keys
In this repository we are preffering ssh method to sync with upstream. 

Followup on https://help.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh and configure them so that you would be able to using `git clone git@github:name/repo` instead of HTML method which is slow and ineffective


## Action
#### Clone repository
To get repository accesible in your local system you need to 'clone it' (https://git-scm.com/docs/git-clone)
```sh
# Clones repository owner/repository in /usr/src/repository using ssh method on git
git clone git@github.com:owner/repository.git /usr/src
```

To get the hyperlink for kreytricks use following: 
![image](https://user-images.githubusercontent.com/11302521/68484380-28c33900-020b-11ea-91b4-e0e31123b3b1.png)

#### Remote management
Make sure that you have kreytricks in your 'remotes' (https://git-scm.com/docs/git-remote)

Remotes are used for fetching from remote repository and can be listed using:
```sh
# List all remotes in current working directory
git remote -v
# List all remotes in path/to/git/dir 
git worktree=path/to/git/dir remote -v
```
#### Fetching references
Make sure that your git has all referenced fetched
```sh
# Fetch all references from all remotes
git fetch
```

#### Pull your expected commit

##### Using cherrypicking
Cherry-picking is used to pull one commit (https://git-scm.com/docs/git-commit) from any branch in your current branch.

```sh
# Pull commit in your current working directory and current branch
git cherry-pick commit
# Pull commit in path/to/git/dir and current branch in path/to/git/dir
git worktree=path/to/git/dir cherry-pick commit
```

Example of commit: `64357ff1712a5c937c460b5847cad562ce3975f0`

#### Using branch directly
If you want to fetch whole branch and keep your current git directory synced, then you need to add `remote` from which you are fetching the branch

```sh
# Add remote from 'git-url' and identify it as 'name' in your current working directory
git remote add name git-url
# Add remote from 'git-url' and identify it as 'name' in path/to/git/dir
git worktree=path/to/git/dir remote add name git-url
```

After you've added an expected 'remote' you can fetch commits from that remote assuming that your branch has same history as branch 
```sh
# Pull 'branch' from 'name' (which is identifier for 'remote') in your current working directory and your current branch
git pull name branch
# Pull 'branch' from 'name' (which is identifier for 'remote') in path/to/git/dir and your current branch
git worktree=path/to/git/dir pull name branch-on-remote
```

If 'history' in your git directory is different from 'branch' from your selected 'remote' you need to use `git merge` (https://git-scm.com/docs/git-merge)
```sh
# Merge branch on remote to your current branch in your current working directory
git merge remote branch-on-remote
# Merge branch on remote to your current branch in path/to/git/dir
git workdir=path/to/git/dir merge remote branch-on-remote
```

Or if you need to merge a commit
```sh
# Merge commit from all your known remotes in your current working directory
git merge --commit commit
```

#### Test expected commit
```sh
# Invokes load_name_of_function() from path/to/git/dir/usr/src/winetricks with windows environment set on value of WINEPREFIX
WINEPREFIX="path/to/somewhere/in/system/where/we/are/going/to/make/a/new/windows/environment" path/to/git/dir/usr/src/winetricks name_of_function
```