
Test/run nvOC 19-2.1 beta in existence with current 19-2.0 stable.

Beta testing and upgrading is only possible if you have access to local machine to edit gnome-terminal profile. 

### Step 1:

`git clone --depth 1 --branch 19-2.1  https://github.com/papampi/nvOC_by_fullzero_Community_Release.git /home/m1/NVOC/testing`

`cd /home/m1/NVOC/testing`

`git submodule update --init --depth 1 --remote miners`

`cd miners`

`bash nvOC_miner_update.sh`


Edit your new 1bash:
`/home/m1/NVOC/testing/1bash`

### Step 2:
Create new gnome-terminal profile and start up command:

gnome-terminal menus: Edit > Preferences > Profiles > Clone the mining profile and edit the clone.

Rename the cloned mining profile to "mining-beta", "mining-testing" or whatever you like.

In 2nd tab from left, "Command" change custom command.

from :

`/home/m1/2unix`

to:

`/home/m1/NVOC/testing/2unix`

Choose the "Profile used when launching ..." to the one you made.

### Step 3:

It's better to reboot, to start fresh.

But you can also do:

`./nvOC stop`

gnome-terminal will be closed, open it again, it should start with the new profile.

### Switch back 
To switch back to 19-2.0 stable just change the "Profile used when launching ..." in gnome-terminal profiles. If you are in a remote situation and you don't like TeamViewer you may find this script helpful https://pastebin.com/sxegp8C4

 
### Updates:

Update nvOC to latest commit:

`cd /home/m1/NVOC/testing`

`git pull origin 19-2.1`

Update nvOC/miners to latest commit:

`cd /home/m1/NVOC/testing/`

`git submodule update --remote miners`

`cd miners`

`bash nvOC_miner_update.sh`


### Always keep a copy of your 1bash (old, new, beta, ....) in a safe place.
### Please post your issues and found bugs in bitcointalk forum or GitHub issues.
