The NodeJS ecosystem relies heavily on tools, most of which are also written in NodeJS, to facilitate many of the tasks associated with modern application development.  The benefits of some of these tasks are outside the scope of this documentation, but the roles that the tools play into those tasks will be touched upon here.  Additionally, there are many external tools which are helpful in the maintenance, continuous integration (CI), and deployment of projects which are used in many of the projects associated with this organization.

# Development Lifecycle Tools

## Package/Project Management `npm`
<img src="https://docs.npmjs.com/images/npm.svg" width="50" /> stands for '**Node Package Manager**' and comes bundled with Node and is used to manage dependencies, process scripts, version number, and project links to repository and artifacts. The `npm` tool connects a node project to over 600,000 Open Source Node modules (dependencies) through npmjs.com -- The NPM Module Registry.   It manages much of this through the use of a `package.json` and `package-lock.json` files located in the base folder of a project.

The command line help for the `npm` tool is as follows:
```
Usage: npm <command>

where <command> is one of:
    access, adduser, audit, bin, bugs, c, cache, ci, cit,
    completion, config, create, ddp, dedupe, deprecate,
    dist-tag, docs, doctor, edit, explore, get, help,
    help-search, hook, i, init, install, install-test, it, link,
    list, ln, login, logout, ls, outdated, owner, pack, ping,
    prefix, profile, prune, publish, rb, rebuild, repo, restart,
    root, run, run-script, s, se, search, set, shrinkwrap, star,
    stars, start, stop, t, team, test, token, tst, un,
    uninstall, unpublish, unstar, up, update, v, version, view,
    whoami

npm <command> -h     quick help on <command>
npm -l           display full usage info
npm help <term>  search for help on <term>
npm help npm     involved overview

Specify configs in the ini-formatted file:
    ~/.npmrc
or on the command line via: npm <command> --key value
Config info can be viewed via: npm help config
```

The `package.json` file maintains all the information that is needed for the project and its dependencies. The `package-lock.json` file maintains an exact dependency tree so that running `npm install` on a new system will install identical versions of all dependencies as listed in the `package-lock.json` file.  This helps ensure that the project will work from environment to environment.

Installed dependencies are placed in the `node_modules` folder within the base folder of the project.  It is a common practice to exclude this folder in the `.gitignore`, so that it is not pushed to the repo because NodeJS is supposed to be platform agnostic and some dependencies have native hooks that are installed when `npm install` is run on a specific platform.  Additionally, the `node_modules` can often have thousands of files due to sub-dependencies and this can bloat a repository and make it very slow to update or clone.

## Task Runner `gulp`
A task runner allows for repetitive tasks, that also need some level of programmability, to be performed in a 
consistent and automated way. `gulp` is a task runner tool, written in NodeJS, that help facilitate this function. Similar to a `make` and `MAKEFILE`s common on *nix operating systems, Gulp helps automate common tasks, such as build and cleanup.  Gulp makes use of a `gulpfile.js` which is located in the base folder of a project.  

The `gulp` CLI is usually installed globally through the use of the command `npm i -g gulp-cli gulp`.

`gulp` can be invoked on the command line by simply invoking `gulp`.  This will typically execute the `default` task outlined in the `gulpfile.js`.  Other tasks can be invoked directly by calling the CLI with the task name directly -- `gulp othertasks`.

An example `gulpfile.js` looks something line this -- 
```js
const gulp = require('gulp');
const mocha = require('gulp-mocha');

gulp.task('test', () => {
  return gulp.src('test.js', { read: false })
    .pipe(mocha({ exit: true }))
    .pipe(exit())
    .once('error', () => {
      process.exit(1);
    });
});

gulp.task('default', ['test']);
```

Gulp allows tasks to be strung together (lint, test, build, etc.) with a common failure point (error code), which is necessary for the proper automation of Continuous Integration.

## Test Runner `mocha`
A test runner provides an automated and programmatic way to run Unit and Integration tests. `mocha` facilitates this by looking for the `test/index.js` file from the base project folder, or by specifying a file or wildcard pattern and running them individually.  Mocha test scripts are often paired with `chai` a NodeJS assertion library that makes writing test simpler for Mocha.

An example of a typical test script appears as follows:
```js
const chai = require('chai');
const expect = chai.expect;

// Describes a suite of tests (these can be nested)
describe('Common Tests', () => {
  before(() => {
  });

  beforeEach(() => {
  });

  after(() => {
  });

  afterEach(() => {
  });

  // Describes an Individual Test (IT)
  it('Test 1', () => {
    expect(1).to.be.equal(1);
  });

  it('Test 2', () => {
    expect(2).to.be.a('string');
  });
});
```

And the output of this test would be as follows:
```
  Common Tests
    ✓ Test 1
    x Test 2 
```

If any test fails, then `mocha` returns a non-zero error code which can be captured.

## Code Coverage `istanbul`/`nyc`

Istanbul (command line tool `nyc`) places file watchers and listeners in every function and line of code that is touched as another tool runs.  Typically, this is run with Mocha, but it is compatible with other test runners.  The purpose of this wrapping tool is to watch code execution and how files are touched during execution.  This allows reports on the level of test coverage to be generated.  

Execution of Istanbul is typically done as `nyc mocha --exit`

Typical output from Istanbul looks as follows:
```
-------------------------|----------|----------|----------|----------|-------------------|
File                     |  % Stmts | % Branch |  % Funcs |  % Lines | Uncovered Line #s |
-------------------------|----------|----------|----------|----------|-------------------|
All files                |    83.24 |    63.32 |    78.91 |    83.25 |                   |
 app                     |    94.66 |       75 |     92.5 |    94.66 |                   |
  server.js              |    94.66 |       75 |     92.5 |    94.66 |... 40,468,469,470 |
 app/controllers         |     76.4 |    58.75 |    77.21 |    76.35 |                   |
  admin.js               |    68.71 |    48.94 |    60.32 |    68.71 |... 85,486,490,491 |
  auth.js                |    81.13 |    68.18 |    85.71 |    81.13 |... ,87,88,112,119 |
  customer.js            |    70.33 |    57.14 |    80.49 |    70.33 |... 99,323,324,331 |
.
.
.
 config                  |      100 |      100 |      100 |      100 |                   |
  config.js              |      100 |      100 |      100 |      100 |                   |
-------------------------|----------|----------|----------|----------|-------------------|
```

## Code Standards & Linting `eslint`
Code Standards and Linting tools help ensure that all code conforms to a specific standard. `eslint` is a tool that looks at a `.eslintrc.json` file (which defines the rules for JavaScript code) in the base folder of a project and then analyzes all code within a project to check for its conformity to those rules.

`eslint` can be run from the command line, but it is typically installed as a task within the `gulpfile.js` and script rules in `package.json`

The output of `eslint` looks similar to the following:
```
~/repos/dealerslink-project/index.js
    4:7   error    'baseConfig' is assigned a value but never used    no-unused-vars
    5:7   error    'pkg' is assigned a value but never used           no-unused-vars
  109:5   warning  'record' is never reassigned. Use 'const' instead  prefer-const
  114:5   warning  'sns' is never reassigned. Use 'const' instead     prefer-const
  131:36  warning  Don't make functions within a loop                 no-loop-func
  131:37  error    Identifier name 'v' is too short (< 2)             id-length
  136:37  warning  Don't make functions within a loop                 no-loop-func
  136:38  error    Identifier name 'v' is too short (< 2)             id-length
  169:23  error    'chunk' is defined but never used                  no-unused-vars
  174:22  error    Identifier name 'e' is too short (< 2)             id-length

✖ 10 problems (6 errors, 4 warnings)

Message:
    Failed with 6 errors
```

## Git Lifecycle Hooks ('husky')
Husky is an extension for `npm` that adds script hooks in the `package.json` for specific Git lifecycle events. The section of the `package.json` file relating to Husky and Git hooks looks as follows:
```
  "husky": {
    "hooks": {
      "pre-commit": "npm run build",
      "pre-push": "npm run build"
    }
  },
```

These hooks are automatically run whenever git triggers the associated lifecycle events. In the case of the example above, prior to a commit or push, the command `npm run build` is invoked. If the command results in an error, then the associated event is cancelled.   In this way, code which doesn't pass test or linting will not be pushed or committed, ensuring better code quality.

## Code Documentation `jsdoc`
In cases where automated code documentation generation is required, then JSDocs3 `jsdoc` is used to process source files within a project and generate code documentation.  JSDocs3 processes specially formatted comments within source files in context of the code to create the desired documentation.  The following code is an example of possible code with documentation:
```js
/**
 * @class AdminController
 * @classdesc AdminController Class
 * @param {!Object} params - The object containing all Controller parameters.
 * @example
 * const adminController = new AdminController(params)
 */
class AdminController {
  constructor(params) {
  }
}
```

# Front-End Development Tools

## Bundling, Minification, and Code Splitting `webpack`
`webpack` is a tool written in NodeJS which handles the gathering of all code and style resources for a project that is client-facing, and condensing them all into a single file (or into deliberately split multiple bundles which can be loaded dynamically as needed for additional optimization). It is also used for uglifying/minifying the code so that it is smaller and non-human readable.  These techniques are used to decrease the size of files that are loaded on the front-end to ensure a responsive user experience.

## Modern Stylesheets `sass`
`sass` is a tool which facilitates the transpiling of `.scss` files down to `.css` files.  Sass/Scss is a superset of CSS which provides better code readability and maintenance of stylesheets for web applications.

# Back-end Tools

## Process Manager `pm2`
`pm2` stands for **'Process Manager v2'** and is used to run and maintain the status standalone NodeJS applications which are designed to run on a server. For example, a REST API service writen in Node.  The basic commands for pm2 which are useful to know to inspect the status of a *daemonized* application are as follows:

 * List application -- `pm2 list`
 * Start Application -- `pm2 start <file> -i <instance count> --name "<appname>" -- <appOptions>`
     * `<file>` -- Is the `node <file>` that you want Node to run and to be daemonized
     * `<instance count>` -- Typically this is `1`, but some applications may be run with more than one instance
     * `<appname>` -- This is the name of the application inside of `pm2`
     * `<appOptions>` -- After the trailing double-dash (`--`) all options on the command line are passed to the application handler. This is equivalent to `node <file> <appOptions>`.
 * Restart Application -- `pm2 restart <appname>`
 * Stop Application -- `pm2 stop <appname>`
 * Monitor Application -- `pm2 monit`

**Note**: Care should be used when monitoring, some applications can deadlock the terminal so it is advise to not stay connected to an application with a large amount of Console output.

# Additional Tooling 

## Python Tools
All Python tools require Python and `pip` to be installed so that the tooling can also be installed

### AWS CLI `aws`
The AWS CLI (`aws`) is used for handling provisioning of AWS resources from the command line. It is necessary to automate many AWS provisioning and deployment processes.  It is also used for packaging deployment bundles for some AWS services.  It is a necessary tool for any CloudFormation packaging and deployments. 

### AWS Serverless Application Module(SAM) CLI `sam`
The AWS SAM CLI is used for local testing of API Gateway and Lambda applications. It requires that `Docker` is installed on the system so that a local instance of Lambda or API Gateway can be run.

## Ruby Tools
All Ruby tools require Ruby and `gem` to be installed so that the tooling can also be installed

### Travis-CI CLI `travis`
The Travis-CI CLI tool is used to help setup the connection from the repository and Travis. It is also used to encrypt files which can be encrypted within the Travis build container when it runs, builds and deploys.  It is largely used for this encryption of variables and files so that sensitive resources required for deployment (such as SSH keys) can be safely encrypted and stored within the repository

## Local Tools

## Docker
Docker is a virtual instance container system that allows for virtual instances of different operating system to be run locally on-demend.  This is useful for building an application for specific native dependencies which may not match the system being used for development.  It is also useful for testing an application for the environment it will run in.

## External Tools

### Travis CI
Travis CI (Continuous Integration) is a Cloud-based Container Instance Build and Deployment system.  Travis can listen for changes on a GitHub repository and then launch a build based on information in the `.travis.yml` definition file which is located in the base folder of the project.  The `.travis.yml` file defines the build container environment, any services that should be running, the steps to take for the build, and any after steps that should occur after the build -- such as deployment.  Travis also allows for the encryption of variable data that will be available in the build environment, such as credentials, which can be then bundles as a part of the build step.  In this way it is possible to keep all protected deployment information stored in the project in an encrypted form.

### AWS Code Pipeline
AWS Code Pipeline connects changes made in GitHub and S3 buckets to other application and deployment steps, such as Code Deploy. 

### AWS Code Deploy
AWS Code Deploy allows for automated deployment of bundled application data to AWS resources. Typically, this is used to automate the deployment to EC2 resources.  Code Deploy looks for an `appspec.yml` file located in the root of the bundle, typically this is the base folder of the project, to dictate what happens next.  Code Deploy then interfaces with the CodeDeploy service which runs on an EC2 instance, delivers the bundle, and then runs through the lifecycle hooks detailed in the `appspec.yml`.  This is used so that Deployments can be made in a consistent and automated way.

It is important that the AWS CodeDeploy Service is installed and running on the EC2 instance that will be using it. Additionally, the EC2 instance must have an IAM role attached to it with the `AWS CodeDeploy Service` permissions in order for the service to interface correctly.