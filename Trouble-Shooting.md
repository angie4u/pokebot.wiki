## Node version error
If you publish your v4 bot to Azure Web App, you will get some error for async.
Default node version for Azure web app is 6.9.1 and async only support for node v7 or higher.
You should update node version. (I recommend to use 7.1.0, not using 8.1.4. It causes strange error!)

**Node Default Version 변경하기** 

Application Settings에서 WEBSITE_NODE_DEFAULT_VERSION 값을 변경
* [https://blogs.msdn.microsoft.com/azureossds/2016/04/20/nodejs-and-npm-versions-on-azure-app-services/](https://blogs.msdn.microsoft.com/azureossds/2016/04/20/nodejs-and-npm-versions-on-azure-app-services/)

## Environment Variable Support
Credentials like AppId, AppPassword is stored in '.env' file.
Please create .env file to your local source code file and Azure Web app bot side, then add line .env to .gitignore file not to upload credential info.  
To refer to the values in the .env file, you should install 'dotenv-extended' npm package and then need to add a command to use it.
```
npm install --save dotenv-extended
require('dotenv-extended').load() // add this line to app.js file 
```

