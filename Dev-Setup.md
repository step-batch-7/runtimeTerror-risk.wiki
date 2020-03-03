## required tools
1. nodejs

    If you have already installed node version 12.13.1, ignore it

   [download node](https://nodejs.org/dist/v12.13.1/node-v12.13.1.pkg) and install 

2. code editor 

      visual studio code (current version)

      to install visual studio code [click here](https://code.visualstudio.com/docs/?dv=osx)

## Setup for development
To contribute for this project you need to do the following things.

1. clone the repository

`git clone https://github.com/step-batch-7/runtimeTerror-risk.git`

2. install dependencies 

`npm install`

3. eslint rules

   eslint rules already in repository, to setup eslint run this command

   `npx eslint --init`


## project skeleton

   public directory for frontend code (user interface) 

   test directory for unit testing

   src directory for source file of node js

   scripts directory for dev setup, there is pre-commit hookup shell command; **make sure you run this script at once, before start writing the code.**

   #### to run hookup scripts go to your project directory then run these commands

   ``` chmod +x scripts/gitHooks.sh
       ./scripts/gitHooks.sh ```



