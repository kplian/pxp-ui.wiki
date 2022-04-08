### Install and configure

To install pxp-ui you need to follow theses steps:

1. You need to have pxp-nd installed to continue you can check:

    https://github.com/kplian/pxp-nd/wiki/Installation-pxp-nd

2. Recommended version of node.js starting from version 14 https://nodejs.org/ 

3. Check node version (in console)

    `node -v`

4. Check npm version (in console)

    `npm -v`

5. You must have pxp-cli version available in npm installed globally.

    https://www.npmjs.com/package/cli-pxp

6. Check cli-pxp version (in console) you need the latest version.

    `pxp --version`

7. In terminal, run the following command to install a new pxp-ui app.

    ``` pxp --newUi <name of your project> ```

- The above command will create and install the project dependencies, now set your environment variables (`.env file`) that it will be necessary to connect your project to a backend, also set the `src/config.tsx` file.

8. You can configure your environment to connect to a rest port or some additional configuration in the `.env` file.

```
# Configuration connect with PXP-ND app
REACT_APP_PROTOCOL=http
REACT_APP_HOST=localhost
REACT_APP_BASE_URL=api 
REACT_APP_MODE=cors
REACT_APP_PORT=3200
```
9. You have a static menu in this configuration, you can see more detailed information in this link:
    
    https://github.com/kplian/pxp-ui/wiki/Static-menu

10. After config is ready you can start the application with:

    `yarn start`

Update the material-ui libraries if you have any problems installing

`yarn add @material-ui/core`

`yarn add @material-ui/icons`

- You finally have the pxp-ui working properly.