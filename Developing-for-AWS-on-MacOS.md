# MacOS
Building on MacOS can be done relatively easily with the use of the Terminal and a few extensions.  Use the following instructions to set up your environment.

1. Install your Editor. See the [NodeJS Standards](https://github.com/DealersLinkDevTeam/node-base-project/wiki/NodeJS-Standards#install-your-editor) for more details.
2. Install [Homebrew](http://brew.sh/).
3. Open the terminal and install `nvm` -- `brew install nvm`
4. Use `nvm` to install Node 10 -- `nvm install 10; nvm use 10` (this could be another version of Node as well depending on the environment you're building for -- Lambda will typically be developed using Node v8.10 or v6.10)
5. Now, running NodeJS from the Linux terminal should be the Ubuntu specific version. You can check by running `node --version`
6. Install Python and Git Flow --- `brew install python git-flow-avh` (MacOS comes with Ruby and Git)
7. Use `pip` (comes with Python) to install the AWS command line tools -- `pip install --upgrade awscli aws-sam-cli`
8. Use `gem` (comes with Ruby) to install the TravisCI command line tools -- `gem install travis`
9. Follow the remaining instructions in [NodeJS Standards](https://github.com/DealersLinkDevTeam/node-base-project/wiki/NodeJS-Standards#recommended-global-packages) for setting up the Node environment.

Once Node and Node global packages, Ruby, Python, Git, Git Flow, TravisCI, and the AWS tools are installed, you can complete any build steps as outlined in repos from the Terminal.
