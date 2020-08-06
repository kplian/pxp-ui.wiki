## PXP-UI

This is the new front end for PXP framework, it's completely developed with React's Material UI library. You can use to develop PXP applications, web and mobile custom applications and even web pages if you need to use some of our components 


## Installation
To install pxp-ui you need to follow theses steps:

* Go to https://nodejs.org/ and install node (usually download recommended version)

* Check node version (in console)

    `node -v`

* Check npm version (in console)

   `npm -v`

* You can use npm to manage the application or install yarn if you prefer it:

   `npm install yarn --global`

* Once you are ready you can download pxp-ui repo

    `git clone https://github.com/kplian/pxp-ui.git`

* In pxp-ui folder install application
   
    `yarn install`

* Once application is installed you can create configuration files (inside your root project folder): .env, src/config.js and src/index.js. These files can be created as copy of sample files env.sample, src/config.sample.js and src/index.sample.js

* If its the case that you have a pxp back-end, you can only modify back-end information data in .env and you'll be ready to go:

```javascript
REACT_APP_URL_LOGO=https://react-material-kit.devias.io/static/logo.svg
REACT_APP_HOST=amazon.kplian.com
REACT_APP_BASE_URL=lib/rest
REACT_APP_MODE=cors
REACT_APP_PORT=80
REACT_APP_PROTOCOL=http
```

* After config is ready you can start the application with:
   
    `yarn start`

* Usually your application will be hosted in http://localhost:3000/

## Creating a new System

If you want to create a new system what you need to do is:

* Create a folder inside src for example src/mysystem
* Inside your folder you can create your own index.js and config.js files (copy from index.sample and config.sample)
* 

If you need special configurations you can see  these pages:



  
  

