Parent page: [[Developing]]

##Setting up
* [Set Up Git in Linux](https://help.github.com/articles/set-up-git#platform-linux)
* [Set Up Git in Mac](https://help.github.com/articles/set-up-git#platform-mac)
* [Generating the ssh key](https://help.github.com/articles/generating-ssh-keys)

##Cloning

    $ git clone git@github.com:amraboelela/myOS kit
    $ git clone git@github.com:amraboelela/myOS.wiki wiki-kit
    $ git clone git@github.com:PepperMob/pmclient.git -b development PepperMob
    $ git branch -r
    $ git status
    $ git commit -a . -m "message"
    $ git push
    $ git pull
    $ git merge origin/development

##Difference

    $ git show 9b8410b5835
    $ git show --name-only 9b8410b5835

##Log

    $ git log --after={1.day.before}
    $ git log --after={12.hours.before} | sed '/commit /d' | sed '/Merge: /d' | sed '/Author: /d' | sed '/Date: /d' | sed '/^$/d' | sed 's/    //'
    $ git log --oneline --after={24.hours.before} | sed 's/^[^ ]* //' | sed '/Merge branch /d'

##Roll back 1 commit
* If the non wanted commit is the 5th, then do the following then remove the non wanted commit from the list then save.

    $ git rebase -i HEAD~5

##Permanently remove folders
    $ git filter-branch -f --tree-filter 'rm -rf vendor/gems' HEAD
    $ git filter-branch --index-filter 'git rm --cached --ignore-unmatch filename' HEAD
    $ git push origin master --force

##Clear all git history

    myproject$ rm -rf .git
    myproject$ git init
    myproject$ git add *
    myproject$ git commit -a
    myproject$ git remote add myproject git@github.com:amraboelela/myproject
    myproject$ git push myproject master --force

##Creating new branch

    $ git clone git@github.com:PepperMob/pmclient.git -b jalapeno PepperMob_2.1
    $ cd PepperMob_2.1/
    $ git status
    $ git branch
    $ git branch PepperMob_2.1
    $ git branch
    $ git checkout PepperMob_2.1
    $ git push -u origin PepperMob_2.1
    $ git branch -a
    $ git branch
    $ git branch -d jalapeno
    $ git branch
    $ git push

