These are the steps you need to follow to deploy a pxp-ui application in a centos 7 server:

### * Install node

`sudo su`

`curl -sL https://rpm.nodesource.com/setup_12.x | sudo bash -`

`yum clean all && sudo yum makecache fast`

`sudo yum install -y gcc-c++ make`

`yum install -y nodejs`

### * Test node is correctly installed

`node -v`

### * Install yarn

`npm install yarn --global`

### * Create a folder for your application

`mkdir /var/www/html/pxp-ui`

### * Inside your application folder add express

`yarn add express`

### * Inside your application folder create a file server.js with this content:

```javascript
const express = require('express');
const path = require('path'); // this is to use path.join method
const app = express(); // create express app
const publicPath = path.join(__dirname,'build'); // our publich path is current dir / public
app.use(express.static(publicPath)); // let's redirect content to public path

app.get('*', (req, res) => {
    res.sendFile(path.join(publicPath, 'index.html'));
}); // this is for react router work, if route is nto handled by server it'll redirect to index.html

app.listen(3000, () => {
    console.log('server is up');
}); //here specify port to run server
```
You can remove comments in previous code

### * In your local machine application ensure that env.production file is correctly configured:

```javascript
REACT_APP_URL_LOGO=https://react-material-kit.devias.io/static/logo.svg
REACT_APP_HOST=amazon.kplian.com
REACT_APP_BASE_URL=lib/rest
REACT_APP_MODE=cors
REACT_APP_PORT=80
REACT_APP_PROTOCOL=http
```

You can see more about environment variables in pxp-ui here:

### * In your local machine application you can run command to generate build:

`yarn build`

This will create or update build folder, which must be copied to server root application folder

### * Run server:

`node server.js`

### * Ensure your server allows port 3000(it can change according to your server.js file) connections:

`firewall-cmd --permanent --add-port=3000/tcp`

`firewall-cmd --reload`

### * Keeping your node process alive with pm2

Install pm2:

`npm install pm2 -g`

Generate systemctl scripts for centos:

`pm2 startup centos`

Add script to pm2

`pm2 start /var/www/html/pxp-ui/server.js --name "pxp-ui"`

Save configuration with:

`pm2 save`

You can start, stop and restart application with:

`pm2 stop server`
`pm2 start server`
`pm2 restart server`

You can enable, disable, start, stop and status pm2 with:

`systemctl status pm2-root`

You can list your applications with:

`pm2 list`

### * Congratulations!!! you should have your pxp-ui production environment running 