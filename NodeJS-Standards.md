# NodeJS Standards
Depending on the project, the correct version of NodeJS should be used for testing and building. To ensure that the
proper version of NodeJS is running in your environment, the following criteria should be observed.

  * Unless otherwise specified, projects should use the most recent 10.X build of NodeJS
  * AWS Lambda Projects should use NodeJS 8.10

Previously Node 9 was used because Node 10 has some breaking changes, but 10 has stabilized and 9 has reached End of Life.

To ensure that the proper version of NodeJS is in use the `nvm` tool should be installed and used to maintain the version of Node in use.

# Before you Start
## Install your Editor
It is recommended that you have selected and installed an editor to use for your NodeJS work. We recommend [Atom.io](https://atom.io) since it is written with Node and has support for most common development scenarios out-of-the-box. Additionally, Atom is hackable and allows additional features to be added to the editor through packages. There are a number of useful additional community packages we recommend installing when using Atom; these are:
  * Sublime-Style-Column-Selection -- Provides the ability to create multi-line column selection within Atom.
  * language-babel -- Transpiler for JSX (React)
  * linter -- Provides the capability to lint code as it is being written to ensure that good code is created.
  * linter-ui-default -- UI for linter
  * pretty-json -- Provides a way to reformat JSON data into a human-readable form
  * todo-show -- Provides a search interface to locate all TODO, FIXME, NOTE style comments
  * whitespace -- Allows converting spaces and tabs between each other easily

To add packages to Atom, go to `Settings > Install`.

## Familiarize yourself with the *nix Terminal
Many NodeJS projects are managed, run, and tested from within the Terminal window. Familiarity with basic [Linux file system commands](https://files.fosswire.com/2007/08/fwunixref.pdf) and the terminal itself are crucial for NodeJS development. 

* On MacOS -- Find the app called `Terminal`
* On Windows 10 -- Install Linux Subsystem for Windows outlined in the [Windows Guide](https://github.com/DealersLinkDevTeam/node-base-project/wiki/Developing-for-AWS-on-Windows)

# Installing NVM

## On Mac
  1. If it is not installed, installed [Homebrew](http://brew.sh/)
  2. Run the following commands:
```shell
brew update
brew install nvm
mkdir ~/.nvm
```
  3. Edit your `~/.bash_profile` and add the following lines:
```
export NVM_DIR=~/.nvm
source $(brew --prefix nvm)/nvm.sh
```
  4. Run the following commands:
```shell
source ~/.bash_profile
echo $NVM_DIR
```
  5. You should see the `~/.nvm` folder echoed back in the terminal
  6. Test the `nvm` command on the command line

## On Ubuntu
  1. From terminal run the following command:
```shell
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash
```
  2. Close and reopen the terminal window
  3. Test the `nvm` command on the command line

## On Windows 10
The native NodeJS installation for Windows is not recommended. Instead perform the instructions provided in the [Windows Guide](https://github.com/DealersLinkDevTeam/node-base-project/wiki/Developing-for-AWS-on-Windows)

***Note:*** Running Node in Windows this way, from the Ubuntu Shell, will be consistent with how it will run in other environments, specifically AWS.

# Using NVM

## Installing a specific version of Node using `nvm`
Once nvm is installed, you should install versions that you will use.

For example:
```shell
nvm install 8.10
nvm install 10
```

## Installing the most recent version of Node using `nvm`
You can install the most recent version of Node using the following:
```shell
nvm install node
```

## Setup default Node version
You can set the default version of Node that is in use using the following:
```shell
nvm alias default node
nvm alias default 10
nvm alias default [version]
```

## Switching between version
You can switch version of Node in use using the following:
```shell
nvm use node
nvm use default
nvm use 10
nvm use [version]
```

## Using the system version of Node
You can use the system installed version of Node, instead of the NVM installed versions using the following:
```shell
nvm use system
nvm run system --version
```

## Listing installed versions
To list the versions of Node installed with NVM, use the following:
```shell
nvm ls
```

## Showing the current version of Node in use
To show the current version of Node in used, use the following:
```shell
nvm current
```

# Recommended Global Packages
The following packages are recommended to be installed globally (e.g. `npm i -g [package]`) for consistent tooling across environments. ***NOTE:*** You must run `npm i -g` for your global dependencies for each version of Node installed with `nvm` after it has been set active with `nvm use`.
 * eslint@4
 * gulp-cli
 * gulp@4
 * mocha@5
 * npm
 * prettier

`npm i -g eslint@4 gulp@4 gulp-cli mocha@5 npm prettier`

## ExpressJS Specific Global Packages
 * express-generator

## React Specific Global Packages
 * create-react-app
 * create-react-class

## Tooling Specific Global Packages
 * nsp -- Package Deprecation and Security Warning Checking
 * snyk -- Package Deprecation and Security Warning Checking
 * pm2 -- Process Manager Daemon for Node applications
 * redis-commander -- Redis exploration/debugging Web Application
