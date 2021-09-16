Edit index.tsx file and delete the third parameter (menu) in configurePxpClient:

Before:

`configurePxpClient(Pxp, renderApp, menu);`

After change:

`configurePxpClient(Pxp, renderApp);`

Then, edit config.tsx file and add menu key in config object, including your system menu application:

<pre>
const config: any = {
  backendVersion: 'v2',
  backendRestVersion: '2',
  applicationName: 'Pxp UI',
  privateInitRoute: 'cart',
  notFoundRoute: '/login',
  defaultTheme: 'KPLIAN',
  accountManagement: {
    recoverPassword: true,
    socialLogin: false,
    signup: false,
    termsOfService: '/',
  },
  menu: {
    system: 'CM',
    mobile: 0,
    includeSystemRoot: true,
    // folder: 'commercial-nd',
  },
};
</pre>

Notice that you need to put your initial route:

`privateInitRoute: 'cart',`