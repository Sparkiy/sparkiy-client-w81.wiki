These tools are used for command line communication with Azure hosted machines.

## Setup

1. Install [Node.js](http://nodejs.org/)
2. Open Node.js Command Prompt as Administrator
3. Install Azure-CLI using followinf command: `npm install azure-cli --global`
4. Visit [this](http://go.microsoft.com/fwlink/?LinkId=254432) website to download Azure Publishing Profile
5. Run `azure account import <PATH>` where <PATH> is path to the just downloaded Azure Publishing Profile
6. Using `azure account show` check if all data is correct

Done

[Source Article](http://msopentech.com/blog/2014/08/07/azure-cross-platform-cli-tools/)