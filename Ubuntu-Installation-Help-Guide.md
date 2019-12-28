1. [Installation steps](#1-installation-steps)
    - [Download installation files](#11-download-installation-files)
    - [Setup virtual machine](#12-setup-virtual-machine)
    - [Install server](#13-install-server)
    - [Setup server](#14-setup-server)
    - [Setup Danbooru instance](#15-setup-danbooru-instance)
    - [Run the Danbooru server](#16-run-the-danbooru-server)
2. [Troubleshooting](#2-troubleshooting)
3. [Additional hints](#3-additional-hints)
    - [SSH session](#31-ssh-session)
    - [SCP session](#32-scp-session)
    - [Delayed jobs](#33-delayed-jobs)
    - [Signing commits](#34-signing-commits)

This guide is particularly geared for running Danbooru as a local instance for testing and development.

- System tested: **Ubuntu 19.10 64-bit**
- VM: Oracle VM VirtualBox Manager

## 1 Installation steps

### 1.1 Download installation files

- VirtualBox: https://www.virtualbox.org/wiki/Downloads
- Ubuntu server: https://ubuntu.com/download/server

### 1.2 Setup Virtual Machine

After installing VirtualBox, load it up and create a new virtual machine.

- Type: Linux
- Version: Ubuntu 64/34-bit.
- Memory size: 1024
- Hard disk: 10 GB
- Network: Add a 2nd network card as the type "Host-only Adapter"
- Optical drive: Choose the Ubuntu server ISO downloaded prior

### 1.3 Install server

Start the VM and follow the various prompts.

- Configure proxy: Skip if it isn't needed.
- Hard disk: Select all of the defaults for setting up the hard disk.
- Profile setup: The fields do not matter, so anything can be used.
- SSH Setup: Set to install an OpenSSH server.
- Extra options page: Select nothing.

Once complete, reboot the server.

### 1.4 Setup server

Log into the server with the username and password set during installation.

First, the server does not include PostgreSQL which must be installed.
```
sudo apt install postgresql-11
```
Then download and run the Danbooru installation script.
```
curl -L -s https://raw.githubusercontent.com/danbooru/danbooru/master/INSTALL.debian -o install.sh
chmod +x install.sh
sudo ./install.sh
```
When the domain prompt comes up, just enter anything, such as "development.donmai.us". Skip the VLAN prompt.

Once that completes, enter the troubleshooting commands mentioned in [Troubleshooting](#2-troubleshooting).
```
sudo -u danbooru bash -l -c 'gem install --no-document bundler'
curl -L -s https://raw.githubusercontent.com/danbooru/danbooru/master/script/install/postgresql_hba_conf -o /etc/postgresql/11/main/pg_hba.conf
/etc/init.d/postgresql restart
```
Logout of the server and then back in as the user "danbooru" when done.

### 1.5 Setup Danbooru instance

Be in the home directory.
```
cd ~
```
Then go to the [Danbooru repository](..) and fork your own instance. On the forked repository, get the clone link by clicking the "Clone or download" button.  To clone the repository, use the command "git clone". The command should look something like the following.
```
git clone https://github.com/YOUR_GITHUB_USERNAME/danbooru.git
```
Once the cloning finishes, go into the newly created "danbooru" directory. Then setup the upstream branch.
```
git remote add upstream https://github.com/danbooru/danbooru.git
```
If you already had a GitHub fork which is not up-to-date, then fetch from the upstream and merge it. If necessary, remove any commits which are not part of the original repository first.
```
git fetch upstream
git merge upstream/master
```
Finish setting the GitHub config using your desired email and name settings.
```
git config --global user.name "YourUsername"
git config --global user.email "your-email@email.com"
```
Then complete the remaining troubleshooting steps from [Troubleshooting](#2-troubleshooting).
```
cp /var/www/danbooru2/shared/config/* ~/danbooru/config
yarn install --check-files
```
After that, enter the bundle commands to finish the install.
```
bundle install
bundle exec rake db:create db:migrate
```

### 1.6 Run the Danbooru server

First check the IP address of the host-only network with the `ifconfig` command. It may need to be installed.
```
sudo apt install net-tools
```
The IP address will be the one located under the "enp0s8" interface. Test that you can ping the VM by opening a command prompt on the host machine and pinging that IP address.

Once that is verified, startup the server.
```
bundle exec rails server --binding 0.0.0.0
```
Then go to a browser on the host machine and enter the VM's IP address followed by the port specifier of 3000.

- Example: http://192.168.56.100:3000
- **Note:** Use HTTP and not HTTPS, as the latter will error out.

It may take a few minutes to load the first time since the webpacker needs to compile, but you can verify that it connected to the server by checking the VM window. It will say "[Webpacker] Compiling...".

To finish setting up the server, go to login and sign up as a user. Once completed, it will take you to your new user profile. As the first created user, it becomes an Admin account.

Once finished with the server, go to the VM window and entering "Ctrl+C", which will cleanly exit the server process.

## 2 Troubleshooting

### 2.1 ERROR:  While executing gem .. invalid option: --no-ri

This occurs during the installation script, and so may not be seen during installation. It is due to the use of the depcrecated `--no-ri --no-doc` options. This error prevents the bundler from being installed, so to install it, execute the following command.
```
sudo -u danbooru bash -l -c 'gem install --no-document bundler'
```

### 2.2 Could not connect to server

Seen after running the database create/migrate command. This occurs because PostgreSQL is not installed on the server. To install it, execute the following command.
```
sudo apt install postgresql-11
```
When it asks if you want to continue, enter "y" and then enter.

After that completes, enter the following commands in sequence.
```
curl -L -s https://raw.githubusercontent.com/danbooru/danbooru/master/script/install/postgresql_hba_conf -o /etc/postgresql/11/main/pg_hba.conf
/etc/init.d/postgresql restart
sudo -u postgres createuser -s danbooru
sudo -u danbooru createdb danbooru2
```

### 2.3 LoadError: cannot load such file -- /home/danbooru/danbooru/config/danbooru_local_config

This error also occurs after running the database create/migrate command. This happens because deployed servers use the `/var/www/` directory for it's configuration information, whereas a local instance uses the repository directory. This can be fixed by copying the files.
```
cp /var/www/danbooru2/shared/config/* ~/danbooru/config
```

### 2.4 error Couldn't find an integrity file -- Your Yarn packages are out of date!

This error also occurs after running the database create/migrate command. This can be fixed by running the following command.
```
yarn install --check-files
```

## 3 Additional hints

### 3.1 SSH session

Connecting to the VM over SSH holds several advantages to using the console window on the virtual machine. First, coping and pasting into and out of the console window is much easier. Second, the program output can be logged, which allows for any useful information or errors to be captured.

First, download an SSH application.

- **Widows:** https://www.putty.org/

#### 3.1.1 Putty

Open the Putty application. Go to **Session** in the sidebar.

- **Host IP address:** This is the same address as noted in the [Danbooru server](#16-run-the-danbooru-server) installation.
- **Saved sessions:** The name of the saved session.

To log the program output, go to **Session** >> **Logging** in the sidebar.

- **Session logging:** Printable output
- **Log file name:** Full path to the log file
    - The browse button can be used for this, even if the file doesn't currently exist.
- **What to do if the log file already exists:** Always append to the end of it.

Then go back to **Session** in the sidebar and click the save button. Now the same settings can be loaded whenever a new Putty window is opened by clicking the session name and then clicking the load button.

Finally, to connect to the virtual machine, click the open button. There will be a prompt to add a new key the first time connecting to the virtual machine. Click to accept, and then a console window will open. The login is the same as the virtual machine.

### 3.2 SCP session

Connecting to the VM over SCP allows an easy transfer of files to and from the server. This can allow for easier editing of files using a preferred program on the host machine.

- **Windows:** https://winscp.net/eng/download.php

#### 3.2.1 WinSCP

Open the WinSCP application. Click "New Site" in the sidebar.

- **Host name:** This is the same address as noted in the [Danbooru server](#16-run-the-danbooru-server) installation.
- **User name:** danbooru

Then click the save button. The "Site name" is what the settings profile will be called in the sidebar. Once completed, ensure the settings profile is selected in the profile, then click the login button. The login is the same as the virtual machine.

### 3.3 Delayed jobs

The server generates delayed jobs after some system or user actions, however they won't get processed by the main server thread. To process these, another thread needs to be started.

First, navigate and log into another TTY console using **Alt+Ctrl** + the F1-F6 function keys (F1 is the original console). Then, start the delayed job worker.
```
bundle exec script/delayed_job run
```

### 3.4 Signing commits

To further verify your user identify when creating a pull request, the commits can be signed with a unique key.

1. Generate a new GPG key.

    https://help.github.com/en/github/authenticating-to-github/generating-a-new-gpg-key

    `gpg` should already be installed, so steps 1 and 2 can be skipped.

2. Add the new GPG key to your GitHub account.

    https://help.github.com/en/github/authenticating-to-github/adding-a-new-gpg-key-to-your-github-account

3. Tell the `git` program about the GPG key.

    https://help.github.com/en/github/authenticating-to-github/telling-git-about-your-signing-key

4. Export the environment settings

```
export GPG_TTY=$(tty)
```
