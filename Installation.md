# Download

jAutochecklist can be downloaded in the [Release section](https://github.com/flyingangel/jAutochecklist/releases).

Everything you need is inside `/build/` folder. Other files are tests and uncompressed source code. 

jAutochecklist also requires [jQuery](http://jquery.com/). You are now ready to [Setup](https://github.com/flyingangel/jAutochecklist/wiki/Setup) the plugin.


# Install using npm and bower

jAutochecklist is also available via [npm](https://www.npmjs.org/) and [bower](http://bower.io/) modules

`npm install jautochecklist [--save-dev]`

`bower install jautochecklist [--save-dev]`

If you are new to them, check the home page of [NodeJS](http://nodejs.org/) and [Bower](http://bower.io/).


### For developpers
Because the package has registered the dependencies. Do the following commands (inside this package) : 

`bower install` To install [jQuery](http://jquery.com/) (for test purpose).

`npm install` To install [Grunt](http://gruntjs.com/) (task runner) and other necessary modules.

You can start to run Grunt task file (assuming your Grunt is installed).

`grunt verify` To check for errors in the JS files.

`grunt build` To compress and build the JS and CSS files if you made a change in the source code.

Source code are in `/src/` and builds are in `/build/`.

Note that `npm` and `grunt` commands have to exist in the environment variable $PATH


# [Setup the plugin](https://github.com/flyingangel/jAutochecklist/wiki/Setup)