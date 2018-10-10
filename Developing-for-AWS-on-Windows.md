# Windows 10

Building on Windows can only be done reliably with Windows 10 using the Linux Subsystem for Windows and Linux Distro that has been built to run within it.  Use the following instructions to set up your environment.

1. Install [Linux Subsystem for Windows](https://docs.microsoft.com/en-us/windows/wsl/install-win10).
2. Follow the instructions in the Linux Subsystem guide to install a Linux distribution of your choice. Any distribution can be used; however, I recommend Ubuntu as the remaining instructions are provided using this.
3. Open the terminal for the freshly installed distribution, and install [`nvm`](https://www.liquidweb.com/kb/how-to-install-nvm-node-version-manager-for-node-js-on-ubuntu-12-04-lts/)
4. Use `nvm` to install Node 10 -- `nvm install 10; nvm use 10` (this could be another version of Node as well depending on the environment you're building for -- Lambda will typically be developed using Node v8.10 or v6.10)
5. Now, running NodeJS from the Linux terminal should be the Ubuntu specific version. You can check by running `node --version`
6. Install Python, Ruby, and Git for your Distribution.  For Ubuntu run `sudo apt-get install python git git-flow ruby`.
7. Use `pip` (comes with Python) to install the AWS command line tools -- `pip install --upgrade awscli aws-sam-cli`
8. Use `gem` (comes with Ruby) to install the TravisCI command line tools -- `gem install travis`
9. Follow the remaining instructions in [NodeJS Standards](https://github.com/DealersLinkDevTeam/node-base-project/wiki/NodeJS-Standards#recommended-global-packages) for setting up the Node environment.

Once Node and Node Global Packages, Ruby, Python, Git, Git Flow, TravisCI, and the AWS tools are installed, you can complete any build steps as outlined in repos from the Linux Terminal.

***NOTE:*** These instructions are for building to EC2 and Lambda environments from a Windows system. If you need to build a Node Application that has native dependency that will run **ON WINDOWS**, then those build steps should be taken from PowerShell or the Windows Command Line.

# Earlier Versions of Windows
Development on earlier versions of Windows can be done with similar steps above, but using [Babun](http://babun.github.io/) (Recommended) or [CygWin](http://www.cygwin.com/)