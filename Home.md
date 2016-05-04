# some history
## _Centralized_ vs _Distributed_ VCS
* 別望文生義
* 分散式 ≡ commit locally
* (Centralized 例子)

# git setup
* Everything of git is in the .git directory (with --global will be in ~/.gitconfig)
  * git config --glocal user.name "Keng-Yu Lin" 
  * git config --glocal user.email "kengyu@hpe.com" 

# git basics
* git clone
* git remote add <NAME> <URL>
  * git remote add upstream git://kernel.ubuntu.com/hwe/fwts.git
  * git push upstream master
  * git push origin master

# advanced git
## rebase
## resolving conflicts