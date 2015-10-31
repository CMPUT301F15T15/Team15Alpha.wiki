First determine if you actually need to submit a pull request. Examples where you MUST use a pull request:

* Added/edited/deleted code
* Made changes to project structure
* Made major changes to documentation

Examples of situations where a pull request isn't absolutely necessary:

* Fixed a typo
* Made a very small (< 3 lines) change to formatting or something which does not affect logic
* Other small minor things, which no one could possibly object to (use discretion)

Git instructions for our project:

1) Fork the CMPUT301F15T15/Team15Alpha repo into your own, then git clone that wherever you want

then do from your local fork in terminal:

        2) git remote add upstream < link for CMPUT301F15T15/Team15Alpha >

        to check if it worked: git remote -v

whenever you are working on something you can make a branch from that fork for your current thing you're working on that is an updated copy of what is in CMPUT301F15T15/Team15Alpha master that you can work on locally in your branch by doing this:

	3) git checkout upstream/master -b < new branch name >

Then you can create pull requests **from github GUI page only** in the CMPUT301F15T15/Team15Alpha  page **via button click (create pull request button)**. Make the pull request from your branch on your Fork.... then once that is pulled and up to date you can delete that branch from your terminal:

        4) git branch -D < branch name >

5) and make a new one again via step 3.... so return to step 3

NOTE: If you want to get your fork up to date with master in the main repo, see this link for a tutorial on how to do that: https://help.github.com/articles/syncing-a-fork/. You don't necessarily need to though because the method above will keep your branches up to date and avoid unnecessary merge commits.
In short can do this: git pull CMPUT301F15T15 < where you want it to update in your fork >

Tips to save time:

* If you upload your ssh public keys to github you don't need to enter your username or password, only the ssh key password (which can be blank if you want!) when you push. The key file can be found at ```~/.ssh/id_rsa.pub``` and can be uploaded to github at https://github.com/settings/ssh. If you don't have a key file already, just run ```ssh-keygen``` to generate one. Note that when you clone a repo, you will need to use the SSH version of the clone link in order for this to actually change anything.

* If you want, you can do it on your github http://www.hpique.com/2013/09/updating-a-fork-directly-from-github/ laziness for the win!