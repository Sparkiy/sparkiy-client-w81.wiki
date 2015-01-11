## Setup guide

We are using [Microsoft Azure](http://portal.azure.com) as Cloud infrastructure provider. Install Azure-CLI by following these [instructions](https://github.com/Sparkiy/sparkiy-client/wiki/Azure-CLI).

1. Create new VM instance of `Docker on Ubuntu Server`
    - Host Name to `discourse` 
    - User Name to `sparkiy`
    - Network Settings: domain name to `discourse-sparkiy.cloudapp.net`
    - Storage Account: create new account named `discoursesparkiystorage.core.windows.net`
    - Resource Group: select already existing group `Web`
    - Location to `North Europe`
2. 