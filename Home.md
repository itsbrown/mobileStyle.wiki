Welcome to the mobileStyle wiki!

#Setting up git on your local machine

1. download and install latest version here: from https://git-scm.com/downloads
2. On your computer, open the Terminal application.
3. Tell Git your name so your commits will be properly labeled. Type everything after the $ here:
    $ git config --global user.name "YOUR NAME"
4. set email address:
    $ git config --global user.email "YOUR EMAIL ADDRESS"

##Clone Repo
1. Go to main page and copy https to clipboard
2. In terminal go to local directory where you want the clone to live
    $ git clone <paste copied url here>
3. If there is already a clone on your local machine you must update before making changes or there will be conflicts when committing
    $ git pull origin <master or branchName>

##Create New Branch
Never work off of the main branch - create new branch
    $ git checkout -b <branchNameHere>

##Add changes and new files to stage
    $ git add <file/s>

##Commit changes to branch
    $ git commit -m "Upload message here i.e. Updated main CSS"

##Push to main repo
    $ git origin <branchName>