You have the configuration of a static menu.

1. In your file `src/pages/index.tsx` you have this configuration for your static menu:

```
import { lazy } from 'react';

const pages: any = {
  APP_MAIN: {
    path: '/main',
    component: lazy(() => import('./demo/Demo')),
  },
  APP_DEMO: {
    path: '/cart',
    component: lazy(() => import('./demo/Demo2')),
  },
};

export default pages;
```
2. in the file `src/config`  you have the `path` of `pages/index.tsx` in `privateInitRoute` is the path where your page will be addressed.

```
backendVersion: 'v2',
  backendRestVersion: '2',
  applicationName: 'Pxp UI',
  privateInitRoute: 'main',
  notFoundRoute: '/login',
  defaultTheme: 'KPLIAN',
```

3. Inside the `demo` folder you have the static menu containers, where you can add more components.

![6](https://user-images.githubusercontent.com/82528422/129989745-caa0fc18-7f27-4fa6-b357-2654a3a2af2a.PNG)

4. In the `src/index.tsx` you have this configuration, the pages file was imported, and a static menu was created.

```
...
import pages from './pages';

const renderApp = () => {
  ...
      <PxpUiApp pages={pages} i18n={i18n} />,
      ...
};

const menu: any = [
  {
    icon: 'account_circle',
    text: 'Main',
    type: 'leaf',
    children: [],
    component: 'APP_MAIN',
  },
  {
    icon: 'add_shopping_cart',
    text: 'Car',
    type: 'leaf',
    children: [],
    component: 'APP_DEMO',
  },
];

...
configurePxpClient(Pxp, renderApp, menu);
```
- With this static menu setting, you can create more static pages.

# Test Login

- You must enter your login, which you have configured, you can see details on this page:

https://github.com/kplian/pxp-nd/wiki/Enable-Authenticacion-Pxp#test

![10](https://user-images.githubusercontent.com/82528422/130073950-14e3227c-3038-4de0-a9dc-a9fcf779f9f6.PNG)

- You can already work on your projects in pxp-ui.