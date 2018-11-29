## Describing where each of the files must be placed on the file system in order to appear in Ubuntu's menu.  Include information about whether or not the file should be executable.  

### For example: The stats.desktop file must be placed in /usr/share/applications and be executable (chmod +x) in order to appear in the ubuntu applications menu.  

Steps to create a custom icon using bash.
1. Download and save a .png or .jpg to the desktop

2. Navigate to Desktop directory. Then create a filename with extension ".desktop"

3. Copy and Paste the code below:

`[Desktop Entry]`

`#Version of Desktop`

`Version=0.1`


`#Name of the file will be display after the "<filename>.desktop" changed to executable`

`Name=Stats`

`#The comment will be shown in the file properties when using navigate to it`

`Comment=Hello ITC-136 - We are making an icon`


`#'Exec' is execute command which tell the OS to execute the command`

`#'gnome-terminal' opened a new window itself `

`#and so each terminal window was handled by its own separate process`

`Exec=/usr/bin/gnome-terminal -e "bash -c '/usr/local/bin/stats; bash'"`

`#'Icon' is the path of the icon image `

`Icon=/home/dainguyen/Desktop/desk_icon.png`


`Terminal=false`


`#Tell the OS about this is the application`

`Type=Application`

`#Tell the OS about the category of the file`

`Categories=Ultility;Application;`


4. After finishing typing, save and quit.

5. Change the file to executable by using "chmod +x <filename.desktop>"

6. Next, clone your github repository.

7. Copy the "stats.sh" created last time by using 
sudo cp stats.sh /usr/local/bin/stats

8. Finally, change the stats to executable file 
sudo chmod +x stats.sh /usr/local/bin/stats
