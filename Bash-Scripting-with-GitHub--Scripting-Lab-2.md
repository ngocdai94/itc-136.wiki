# GitHub Setup Script 
Source Code: [gitSetup.sh](https://github.com/ngocdai94/itc-136/blob/master/gitSetup.sh)

To use this script run the command `bash gitSetup.sh`

The script will ask the user for their username, email, and their GitHub Repository that they want to clone. After that it will automatically setup their username and email in the local of their clone repository.
```
#!/bin/bash
# Filename: gitSetup.sh
# Author: Dai Nguyen
# Description: This script will setup the User's GitHub

echo "Hi, we will setup your GitHub Repository!"
echo "Please type your user name (i.e John Smith): "
read userName
 
echo ""
echo "What is your email address?"
read userEmail

echo ""
echo "What is your repository URL?"
read repoURL

# Split string to get the repository name
# source:
# https://serverfault.com/questions/417241/extract-repository-name-from-github-url-in-bash
basename=$(basename $repoURL)
repoName=${basename%.*}

# Change directory to the repository
cd $repoName/ 

# Setup username and email address in that directory
git config --local user.name $userName
git config --local user.email $userEmail 

# Congratulations message
echo "Congratulations, your git repository has been setup!"
```

# GitHub Refresh Script 
Source Code: [gitRefresh.sh](https://github.com/ngocdai94/itc-136/blob/master/gitRefresh.sh)

To run this script, run the command `bash gitRefresh.sh`

To successfully run this script, the script assumes that the users have already had their clone repository. Therefore, they only want to run the script to update their repository.
```
#!/bin/bash
# Filename: gitRefresh.sh
# Author: Dai Nguyen
# Description: The script will refresh git repository status script

# ASSUMPTIONS:
# Assume the user has clone their repository, or they have repository ready
# on their home directory.

# Constant variables
readonly DIR_CLEAN="nothing to commit, working directory clean"
readonly UPDATED="Already up-to-date."
readonly YES="Y"

# Local variables (not necessary, but it is a good practice to declare at the top)
repoName=""
gitStatus=""
userInput=""
commitAsk=false
lastLineGitStatus=""

############################# FUNCTIONS #################################### 
# Git Pull function
# Update current working branch
function gitPull()
{
	git pull origin master
	commitAsk=true
}

# Git Rebase and Git Merge
# Get changes from the master branch to the working branch
function gitRebase()
{
# Get the current git branch
# Source:
# https://stackoverflow.com/questions/6245570/how-to-get-the-current-branch-name-in-git
	currentBranch=$(git branch | grep \* | cut -d ' ' -f2)
	git fetch origin
	git add -A && git commit -m "Updated file and Upload by Bash Script"
	git rebase -p $currentBranch
}

# Commit all changes to the files and push the file to 
# the master branch
function gitUpload()
{
	#git add -A && git commit -m "Updated file and Upload by Bash Script"
	echo "Please enter your Git username and password to upload files."
	git push origin HEAD:master
}
############################### END #########################################

################################# MAIN ######################################
# Ask user for the repository name
echo ""
echo "What is your repository name you want to refresh?"
read repoName

# Change directory to the repository name
cd $repoName/

# Perform a git status check
echo ""
gitStatus=$(git status)

# Get last line of gitStatus
# source:
# https://stackoverflow.com/questions/39615142/bash-get-last-line-from-a-variable
lastLineGitStatus=$(echo "$gitStatus" | tail -n1)

# Call git pull function if the working directory clean
echo ""
if [ "$lastLineGitStatus" == "$DIR_CLEAN" ]; then
	gitPull
else
	gitRebase
fi

# When the commitAsk is true, this means that current directory of user is nothing to update
# Therefore, when running this script for the first time, it won't ask user to commit and
# upload changes.
#
# However, if it is the other case,
# Ask users if they want to commit their files and upload or they want to do it later
if [ $commitAsk != true ]; then
	echo ""
	echo "Do you want to commit and upload changes to the master branch? (Y/N)"
	read userInput

	if [ "$userInput" == "$YES" ] || [ "$userInput" == "${YES,,}" ]; then
		gitUpload
	fi
fi
################################# END ########################################
```

# Reference Script - Where am I?
Source Code: [whereAmI.sh](https://github.com/ngocdai94/itc-136/blob/master/whereAmI.sh)

Similarly, to run this script, use the command `bash whereAmI.sh`

The script will run and check the user's id, sudo privileges, and list all processes running on their machine.
```
#!/bin/bash
# Filename: whereAmI.sh
# Author: Dai Nguyen
# Description: The script will print out user's information, location, and
# sudo privilege.

# Print out user working location
echo ""
workingPath=$(pwd)
#echo "Listing your working directory location. Press enter to proceed"
#read ""
echo "This is your working directory location: $workingPath"

# Print out user name
echo ""
#echo "Listing the current user on this machine"
#read ""
userName=$(whoami)
echo "The current user of this machine is: $userName"


#  Print out user id
echo ""
userID=$(id -u)
echo "Your user id on this machine is: $userID"

# Check if user has sudo privilege
echo ""
isRoot=$(grep 'sudo' /etc/group | awk -F: '{print $4}')
if [ $isRoot == $userName ]; then
	echo "Congratulations, you have root access"
else 
	echo "Sorry, you  don't have root access"
fi

# List all user processes
echo ""
echo "Below is the list all the processes are running on your machine."
echo "To get more information use 'top'"
echo ""
ps aux
```