This page describes the Grunt build process for assembling the production CSS and JS files.

This theme uses the [Grunt](http://gruntjs.com/) task runner to assemble the needed stylesheets and javascript files used throughout the theme. This system allows us to avoid worrying about things like backwards compatibility via browser-specific prefixes in CSS styles, as well as minifying files to make the theme load as quickly as possible.

## Key files

The grunt process is controlled through `Gruntfile.js` - which can be found in the theme's root directory. This file describes the general steps that Grunt performs. Additional configurations can be found in the tasks/options directory.

Grunt is, like many modern tools, modular in nature. The modules used by our configuration are listed in the `package.json` file, which is located in the theme's root directory.

As mentioned in the first paragraph above, each of the specific steps taken by Grunt is configured via a file in the `tasks/options` directory. There are currently five tasks, two for javascript and three for stylesheets.
