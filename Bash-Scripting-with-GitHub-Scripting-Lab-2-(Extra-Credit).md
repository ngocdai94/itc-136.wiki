# Install Script to The Appropriate Location

Require Source Codes: [installScript.sh](https://github.com/ngocdai94/itc-136/blob/master/installScript.sh) and [gitSetup.sh](https://github.com/ngocdai94/itc-136/blob/master/gitSetup.sh)

Assuming the user put both of the scripts above on the Desktop directory. To install the `gitSetup.sh` to the appropriate location, the script that user want to run is `installScript.sh`. To run that script, use the command `bash installScript.sh`

The script will walk the users through the process, and it will create a filename called `gitSetup.desktop` on the Desktop directory. Next, the script let them know if the file has been successfully created. When the script is finished, the user will see an executable file on the Desktop, which is called [GitSetup](https://github.com/ngocdai94/itc-136/blob/master/gitSetup.desktop)

1. [installScript.sh](https://github.com/ngocdai94/itc-136/blob/master/installScript.sh)
``` 
#!/bin/bash
# Filename: installScript.sh
# Author: Dai Nguyen
# Description: This script will install the "gitSetup.sh" to the
# appropriate location, "/usr/local/bin"

# ASSUMPTIONS:
# The "gitSetup.sh" is located on the desktop.
# No icon image is needed.

# Constant
readonly TEXT_ENTRY="
[Desktop Entry]
Version=0.1
Name=GitInstall
Comment=Git Install Script
Exec=/usr/bin/gnome-terminal -e 'bash -c '/usr/local/bin/gitInstall; bash''
#Icon=/home/dainguyen/Desktop/desk_icon.png
Terminal=false
Type=Application
Categories=Ultility;Application;"

# Get to Desktop folder
cd ~
cd Desktop/

# Create an executable desktop file
touch gitSetup.desktop
echo "$TEXT_ENTRY" > gitSetup.desktop

# Notify user that they will need to enter their root password
echo ""
echo "You may be asked to enter sudo passowrd."

# Install the script to the appropriate location
sudo chmod +x gitSetup.desktop
sudo cp gitSetup.sh /usr/local/bin/gitInstall
sudo chmod +x /usr/local/bin/gitInstall

echo ""
echo "Congratulations, you can now use the GitInstall on the Desktop!"
```

<br />
<br />


2. [gitSetup.sh](https://github.com/ngocdai94/itc-136/blob/master/gitSetup.sh)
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