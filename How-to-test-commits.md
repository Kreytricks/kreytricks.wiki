This documentation is made for testers as a reference on getting the required commit for testing.


## Preparation

### GIT
You are going to need `git` (https://git-scm.com/) which should be available on all linux distributions since that is used for repository management

##### References for package managers:
- apt-based systems: `apt install git`
- pacman-based systems: `pacman -Suy git`
- portage-based: `emerge git`

##### Identify yourself for git
```sh
# 
git config --global user.name  "John Doe"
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

After you've added an expected 'remote' you


# TODO: 
- Test
- What are branches
- What are commits
- What is cherry-picking
- What is cloning
- What is git-url