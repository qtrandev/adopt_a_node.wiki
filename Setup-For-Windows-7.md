**1. Install [Node.js](http://nodejs.org/download/) - follow instructions on [MEAN.io](http://learn.mean.io/#mean-stack-prerequisite-technologies-windows)**
* Download the Windows Installer (.msi) which includes the npm package installer - the Windows Binary option only contains the executable

**2. Install [MongoDB](http://www.mongodb.org) - [Instructions for Windows](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-windows/)**
* For Windows 7, you will likely need to install the mentioned hotfix or MongoDB will not run
* You will be provided a link by Microsoft through email to download the hotfix 
* Windows needs to be restarted after the hotfix

**3. Create a default location for the Mongo DB**
* Ex: C:\DEVELOPMENT\mongodb

**4. Run mongod.exe using the default dbpath**
* Ex: "C:\Program Files\MongoDB\Server\3.0\bin\mongod.exe" --dbpath C:\DEVELOPMENT\mongodb

**5. Run mongo.exe**
* Ex: "C:\Program Files\MongoDB\Server\3.0\bin\mongo.exe"

**6. Install [Git](http://git-scm.com/downloads) if you don't already have it**
* You should install with the recommended options, which will set the PATH environment variable (usually middle option)

**7. Open a Windows command prompt and install grunt**
* npm install -g grunt-cli

**8. Install the MEAN CLI**
* npm install -g mean-cli

**9. Install bower**
* npm install -g bower

**10. Download the Github repository to a folder on your computer**
* [GitHub for Windows](https://windows.github.com/) can be used
* [Eclipse](http://www.eclipse.org/downloads/) has a built-in Egit plugin that can be used - Import/Git/Projects from Git

**11. Go to the project root directory**
* cd C:\x\x\adopt_a_node

**12. Run grunt**
* grunt
* More likely, you'll have to use "grunt --force"
* This make take some time as packages download

**13. Open a web browser and point to [127.0.0.1:3000](http://127.0.0.1:3000)**
* If you have an error, check that MongoDB is running
