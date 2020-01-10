**git** allows backing up, distributing, and merging programming source code file sets.

Before **git** can be used, a file directory need to be setup with at least one repository configuration.  Typically that needs to be done only once.  After that users will create custom labels for the set of all the files that their project needs to work, which **git** calls a branch.

A branch is made before changing and files.  After that any file can be edited and the original file state is preserved by the last branch time the branch updated.  When the new file edits are stable, the user can get a list of all the file changes, add them to a list of updates to make to the branch, then commit the updates to the branch.  Once file changes have been committed to a branch, a new session of file changes can be started without disturbing the last file set (like a game save point).

Branches are also useful for push source code files to remote sites like **github** to share with others.  When code is pushed to public sites, you can then further develop it on your own, show it to your friends, prospective schools, and employers to demonstrate your accomplishments.

Below are instruction to help you use git to save your file changes in a branch, push that branch to a class **github** site, and then get a site link/URL to paste in the Summit Learning Platform.  



## Get Access to Command Line / Terminal

[ In Cloud 9, + NEW TERMINAL - unless you already have one open ]

```
$ cd ~/environment/phasergame2/

$ pwd

  /home/ec2-user/environment/phasergame2

$ ls

  bower.json
  CHANGELOG.md
  ...
  myGame2
  ...
```


## Setup Github Access

[ DO THIS ONCE ONLY ]

```
$ git remote -v

  origin  https://github.com/MattHesby/phasergame2.git (fetch)
  origin  https://github.com/MattHesby/phasergame2.git (push)

$ git remote add summit https://github.com/summitps-shasta/201911_phaser.git

$ git remote -v

  origin  https://github.com/MattHesby/phasergame2.git (fetch)
  origin  https://github.com/MattHesby/phasergame2.git (push)
  summit  https://github.com/summitps-shasta/201911_phaser.git (fetch)
  summit  https://github.com/summitps-shasta/201911_phaser.git (push)
```
Usually a project is created from an existing file set using **git clone**, if so some of the above steps are performed automatically.  Check with an instructor if you are not sure.


## Saving, Uploading, and getting a Github Link of Your Work

[ DO THIS BEFORE YOUR START A NEW CHECKPOINT ]

```
$ git branch

  [ list file set labels locally available ]

$ git branch [username]-[project]

  [ create new file set label of the current files,
    example: rickatech-codething ]

$ git checkout [username]-[project]

  [ start tracking file edits in the new file set / branch ]
```
[ CHECK WHAT CHANGES HAVE BEEN MADE, ADD/COMMIT THEM, UPLOAD THEM ]

```
$ git status -s

  [ this will show what files have changed ]

$ git add -A

  OR

$ git add [ filename ]

$ git commit -m "a cool message what code changed"

  [ this will lock in a backup of your code outside of your cloud 9 IDE ]

$ git branch

    username-base
    username-firstfix
  * username-final <- this is active branch/label to push/upload

$ git push summit [username]-[project]

  summitps-student
  learn1248