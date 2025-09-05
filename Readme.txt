CSU@INT17 MINGW64 ~/OneDrive/Desktop
$ mkdir Bolambot_IT120_Act1

CSU@INT17 MINGW64 ~/OneDrive/Desktop
$ cd Bolambot_IT120_Act1

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1
$ touch Profile.txt

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1
$ touch Education.txt

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1
$ touch Bacckground.txt

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1
$ touch Background.txt

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1
$ touch Readme.txt

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1
$ touch Test.py

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1
$ git init
Initialized empty Git repository in C:/Users/CSU/OneDrive/Desktop/Bolambot_IT120_Act1/.git/

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (master)
$ git add .

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (master)
$ git commit -m "first coommit"
Author identity unknown

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.

fatal: unable to auto-detect email address (got 'CSU@INT17.(none)')

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (master)
$ git config --global user.email "jennylyn.mustacho@gmail.com"

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (master)
$ git config --global user.name "jennylynmustacho-cell"

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (master)
$ git commit -m "first coommit"
[master (root-commit) 4bb259c] first coommit
 5 files changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 Background.txt
 create mode 100644 Education.txt
 create mode 100644 Profile.txt
 create mode 100644 Readme.txt
 create mode 100644 Test.py

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (master)
$ git branch Bolambot_B1

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (master)
$ git branch Bolambot_B2

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (master)
$ git branch Bolambot_B3

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (master)
$ git branch Bolambot_B4

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (master)
$ git branch
  Bolambot_B1
  Bolambot_B2
  Bolambot_B3
  Bolambot_B4
* master

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (master)
$ git add .

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (master)
$ git commit -m "second commit"
[master ff1cad3] second commit
 3 files changed, 12 insertions(+)

Branch 1
 git checkout Bolambot_B1
Switched to branch 'Bolambot_B1'

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (Bolambot_B1)
$ git status
On branch Bolambot_B1
nothing to commit, working tree clean

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (Bolambot_B1)
$ git merge master
Updating 4bb259c..99fb74c
Fast-forward
 Background.txt |  1 +
 Education.txt  |  4 +++
 Profile.txt    |  7 +++++
 Readme.txt     | 91 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
 4 files changed, 103 insertions(+)

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (Bolambot_B1)
$
git add Profile.txt
git add Readme.txt
git commit -m "Add a new file"

Branch 2
git status
On branch Bolambot_B1
nothing to commit, working tree clean

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (Bolambot_B1)
$ git checkout Bolambot_B2
Switched to branch 'Bolambot_B2'

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (Bolambot_B2)
$ git merge master
Updating 4bb259c..99fb74c
Fast-forward
 Background.txt |  1 +
 Education.txt  |  4 +++
 Profile.txt    |  7 +++++
 Readme.txt     | 91 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
 4 files changed, 103 insertions(+)

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (Bolambot_B2)
$ git checkout Bolambot_B1 -- Readme.txt

git add Education.txt
git add Readme.txt
git commit -m "added a new file in branch 2"

Branch 3
git checkout Bolambot_B3
Switched to branch 'Bolambot_B3'

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (Bolambot_B3)
$ git merge master
Updating 4bb259c..99fb74c
Fast-forward
 Background.txt |  1 +
 Education.txt  |  4 +++
 Profile.txt    |  7 +++++
 Readme.txt     | 91 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
 4 files changed, 103 insertions(+)

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (Bolambot_B3)
$ git checkout Bolambot_B2 -- Readme.txt

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (Bolambot_B3)
$ git add
Nothing specified, nothing added.
hint: Maybe you wanted to say 'git add .'?
hint: Disable this message with "git config set advice.addEmptyPathspec false"

CSU@INT17 MINGW64 ~/OneDrive/Desktop/Bolambot_IT120_Act1 (Bolambot_B3)
$ git add Background.txt
git add Readme.txt
git commit -m "Added a new file in Branch 3"


Branch 4
git checkout Bolambot_B4
git merge master
git add Readme.txt
git commit -m "Done all"
