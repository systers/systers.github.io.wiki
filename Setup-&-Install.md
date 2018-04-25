# Setup for Developers

1. Make sure you have downloaded and installed [node](https://nodejs.org/en/download/).
2. Go to [the project repo](https://github.com/systers/systers.github.io/) and fork it by clicking "Fork" 
3. If you are working on Windows, download [Git Bash for Windows](https://git-for-windows.github.io/) to get a full Unix bash with Git functionality.
4. Clone the forked repo to your desktop 

   `git clone https://github.com/YOUR_USERNAME/systers.github.io.git`

5. Initialize Git. 

   `git init`

6. Navigate to your desktop and then into the systers.github.io repo. 

   `cd Desktop/systers.github.io`

7. Install the dependencies in the local node_modules folder.

   `npm install`

8. Run the command specified in the package's 'start' property of its 'scripts' object in the 'package.json' file.

   ` npm start`

9. Open http://localhost:8050 in your browser. You should see a current version of the website and can start contributing!