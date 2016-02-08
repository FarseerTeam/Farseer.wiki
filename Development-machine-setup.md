### Get set up on GitHub  
### WebStorm or your favorite IDE  
If using WebStorm, you are effectively already set up.  Just clone the rep and pull it locally.
* Open the terminal window and navigate to your project directory
* Run ```npm install``` to get all of the components listed in package.json
* ```brew install mongodb``` (you can use either the ```launchctl``` (persistent) or one-time loader as show by the brew install.)  
* ```bower install``` to install all of the components in bower.json  
* ```npm install protractor```  (may be unnecessary ... already in package.json)  
  * from farseer/node_modules/grunt-protractor-runner/node_modules/protractor/selenium run ```./webdriver-manager update --standalone``` to make the selenium standalone server available  
* To validate your installation/setup, go to the terminal window of WebStorm
  * run ```./webdriver-manager start``` in the terminal window to start selenium
  * run ```launchctl load ~/Library/LaunchAgents/homebrew.mxcl.mongodb.plist``` to start mongoDb
  * run ```grunt``` to build the system and run the tests.
  * run ```grunt serve``` and use a browser to navigate to "localhost:__*port_number*__" as specified by the output of the command.  Defaults to 9000.  This allows browser-based interaction with your local site.


