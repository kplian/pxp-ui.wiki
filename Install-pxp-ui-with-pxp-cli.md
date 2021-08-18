### Install and configure pxp-ui

1. You must have pxp-cli version available in npm installed globally.

    https://www.npmjs.com/package/cli-pxp

2. In terminal, run the following command to install a new pxp-ui app.

    ``` pxp --newUi <proyect_file> ```

3. The above command will create and install the project dependencies, now set your environment variables (**.env file**) that it will be necessary to to connect your project to a backend, also set the **src / config.tsx** file.

4. Start the project with the command.
   
    ``` yarn start ```

### Static Main

1. Create a **pages** folder inside the **src** folder of your project.

2. Inside the new folder **pages** a create a file **index.tsx** and inside the file put the code.

```
import React from 'react';

const pages: any = {
  EXA_EXAMPLE: {
    path: '/example',
    component: () => <h1>Hello world!</h1>,
  },
  EXA_EXAMPLE2: {
    path: '/example2',
    component: () => <h1>Welcome to PXP!</h1>,
  },
};

export default pages;

```
3. You must put the path of your page from **src/pages/index.tsx**, in the file of **src/config** like this.

```
    applicationName: 'ERP KPLIAN',
    privateInitRoute: '/example',
    notFoundRoute: '/login',
```
4. Inside your file **src/index.tsx** you must import the file **pages**.

```
import pages from './pages';
```
5. Inside the file **src/index.tsx** and inside *PxpUiApp* you must increase pages.

```
<PxpUiApp pages={pages} i18n={i18n} />,
```
6. Inside **src/index.tsx** you must create the constant menu with the following data to have your menu static.

```
const menu: any = [
  {
    component: 'EXA_EXAMPLE',
    text: 'Example',
    icon: 'user',
    type: 'leaf',
  },
  {
    component: 'EXA_EXAMPLE2',
    text: 'Example 2',
    icon: 'user',
    type: 'leaf',
  },
];
```
7. In the file **src/index.tsx** in **configurePxpClient** you must add the menu.

```
configurePxpClient(Pxp, renderApp, menu);
```
8. You already have the static menu, now you can run the command to start.

```
yarn start
```