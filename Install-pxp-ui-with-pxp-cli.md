# Install pxp-ui with pxp-cli
1. You must have pxp-cli version available in npm installed globally.

    https://www.npmjs.com/package/cli-pxp

2. In terminal, run the following command to install a new pxp-ui app.

    ``` pxp --newUi <proyect_file> ```

3. The above command will create and install the project dependencies, now set your environment variables (**.env** file) that it will be necessary to to connect your project to a backend, also set the **src / config.tsx** file.

4. Start the project with the command.
   
    ``` yarn start ```

![Captura3 1](https://user-images.githubusercontent.com/82528422/126373215-eec2f894-e2f2-481c-abc7-fcf652ed694b.png)



* If you cannot see this view, or you have an error make sure you have empty localstorage data.

5. Depending on its configuration, the application will make a request to bring up the data from its configured menu.
![Captura7](https://user-images.githubusercontent.com/82528422/126373301-6a0efe0c-0409-4ee5-ab8c-fbcdd86ba0da.PNG)

* In the screenshot, notice that you have an object with the data of a menu item, for this item you have configured the **EXA_FormExample** component, you must have this configuration in your pages.

```
    import React from 'react';

    const pages: any = {
    EXA_FormExample: {
        path: '/example',
        component: () => <h1>Hello word!</h1>,
    },
    };

    export default pages;
```

* Note that in the project page configuration I have an object with the same name from the menu of the **EXA_FormExample** request, this is important to display the menu.

```
    urlLogin: 'auth/login',
    applicationName: 'ERP KPLIAN',
    privateInitRoute: '/example',
    notFoundRoute: '/login',
```

* It is important to bear in mind that within the configuration (**config.tsx**) the **privateInitRoute** parameter, in this case with the value of **'/ example'** must also be present in the configuration of your pages, within a page in the **path** field.



6. In the file **src / index.tsx** make sure to add the pages configured in the component **PxpUiApp.**

```
    ReactDOM.render(
        <PxpUiApp pages={pages} i18n={i18n} />,
        document.getElementById('root'),
        );
```
## Extra

* You can also configure a static menu that should have this structure.

```
    const menu: any = [
    {
        uiId: 2,
        code: 'PXPLAN',
        Text: 'CustomMenu Working',
        description: 'Language',
        component: 'EXA_FormExample',
        type: 'leaf',
        children: [],
    },
    ];
```
* Pass the menu constant as a third parameter to the **configurePxpClient** function at the end of the **src / index.tsx** file, consider the same aspects of the step.

* For the right functioning.

```
configurePxpClient(Pxp, renderApp, menu);
```