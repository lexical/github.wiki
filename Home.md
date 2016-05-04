# some history
## _Centralized_ vs _Distributed_ VCS
* 別望文生義
* 分散式 ≡ commit locally
* (Centralized 例子)

# git setup
* Everything of git is in the .git directory (with --global will be in ~/.gitconfig)
  * git config --glocal user.name "Keng-Yu Lin" 
  * git config --glocal user.email "kengyu@hpe.com" 
* github: ssh key (ssh-keygen)

# git basics
* git clone
* git status
* git diff
* git grep
* git commit -s
* git remote add <NAME> <URL>
  * git remote add upstream git://kernel.ubuntu.com/hwe/fwts.git
  * git push upstream master
  * git push origin master

# advanced git
## rebase
## resolving conflicts

# Pull request vs git-email
## as a mail
* https://lkml.org/lkml/2016/5/3/737

## as a pull request
* https://lkml.org/lkml/2016/5/3/752

# github
* https://help.github.com/articles/using-pull-requests/