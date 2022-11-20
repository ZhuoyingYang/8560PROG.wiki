Welcome!
This is the first time to figure out how to use Github, still want teach you some tips!
git init
(Set current location as repository)
(Repository is a directory that Git is asked to monitors for updates or changes)

ls -a
(To display hidden file in the console)

git status
(To check the status for commit and branch of your repo, etc.)

git add xxxxx.xxx xxxxxx.xxxx
(Add file, xxxxx.xxx, to staging area, which is a must-do step before “commit”. This step can be thought as to tell Git that xxxxx.xxx is the file to be monitored to have different versions. xxxxxx.xxxx is the second file that you would like to stage, together with the first file. Second file is optional.)

git add .
(note that there is a dot at the end of the syntax. The syntax is to add everything 
git commit -m “xxxxxxxxx”
(“git commit” maybe has already completed the commit for the current progress of the staged file. Maybe “-m” is something additional which may be not mandatory for this action. But it would be a good idea to at the same time use “-m”. “-m” is to add a message or comment about this commit. )

git log
(Return a message about the history of your commits)

git remote add origin xxxxx
(xxxxx is the Github Repository URL. This command sets the original repository in Github)

git remote -v
(show original repo)

git push -upstream origin xxxxx
(push committed files to the origin repository. And set original repository as default repo to push to for next time push if -upstream origin master is missed out. Xxxxx is a name of the branch that you want to push to.)
git branch
(shows all the branches the repo currently has)

git checkout xxxxx
(xxxxx is the name of a branch. This command switch the branch that Git is currently working on to branch, xxxxx)

git checkout -b xxxxx
(create a branch called xxxxx)

git diff xxxxx
(xxxx is a branch that you want to compare the current branch to)
If there is “minus” sign followed by some text, that means “current branch doesn’t have shown text which exists in branch xxxxx. “plus” sign means the opposite.)

git merge xxxxx
(merge the changes to the current branch from branch xxxxx)

git pull -u origin xxxxx
(xxxxx is the name of a branch that you want to pull things from)

git branch -d xxxxx
(xxxxx is the name of the branch that you want to delete)

git commit -am “xxxx”
(xxxx is the message or comment for this commit. This command works only on files that are already previously staged in another branch. This command is to add and then commit file xxxx in one command line)

git reset xxxxx
(Cancel the latest action on xxxxx)