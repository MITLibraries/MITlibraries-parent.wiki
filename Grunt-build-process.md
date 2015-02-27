This page describes the Grunt build process for assembling the production CSS and JS files.

This theme uses the [Grunt](http://gruntjs.com/) task runner to assemble the needed stylesheets and javascript files used throughout the theme. This system allows us to avoid worrying about things like backwards compatibility via browser-specific prefixes in CSS styles, as well as minifying files to make the theme load as quickly as possible.

## Key files

The grunt process is controlled through `Gruntfile.js` - which can be found in the theme's root directory. This file describes the general steps that Grunt performs. Additional configurations can be found in the tasks/options directory.

Grunt is, like many modern tools, modular in nature. The modules used by our configuration are listed in the `package.json` file, which is located in the theme's root directory.

As mentioned in the first paragraph above, each of the specific steps taken by Grunt is configured via a file in the `tasks/options` directory. There are currently five tasks, two for javascript and three for stylesheets.

### Javascript tasks

`tasks/options/concat.js`

This step combines a number of different smaller javascript files into six master files, which are built in the `js/build` directory:

* production.js
* home.js
* hours.js
* search.js
* map.js
* term-hours.js (Please note that this is no longer needed) 

(need to add table of source files and mappings to the six master files)

`tasks/options/uglify.js`

This step takes the six assembled files from the step above, and minifies each - substituting shorter variable names, eliminating comments and unneeded whitespace. 

### Stylesheet tasks

`tasks/options/sass.js`

This step takes the source stylesheets and compiles them into three master files, in the `css/build` directory:

* global.css
* get-it.css
* hours.css

| Page | global.css | get-it.css | hours.css |
|------|------------|------------|-----------|
| modules/all | Yes | - | Yes |
| main | Yes
| responsive | Yes
| ../libs/fontawesome/css/font-awesome | Yes
| ../libs/fontawesome-MITLibraries/style | Yes
| partials/base | Yes
| libs/base | Yes
| libs/datepicker | - | - | Yes |
| partials/pages/get-it | - | Yes
| partials/pages/hours | - | - | Yes |
(need a table showing what maps into these files)

`tasks/options/autoprefixer.js`

This step takes the three master files and generated needed styles using browser-specific prefixes for the last 10 versions of the major browsers. The new prefixed files are stored in `css/build/prefixed`.

`tasks/options/cssmin.js`

This step takes the three prefixed files and minifies them, collapsing whitespace and making them as small as possible. The resulting files are stored in `css/build/minified`