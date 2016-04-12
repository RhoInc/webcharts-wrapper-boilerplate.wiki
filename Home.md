#Overview

This library provides boilerplate code for creating re-usable webcharts wrapper functions via [node.js](). This boilerplate code extends webcharts to allow users to package together customized behavior beyond those available in the [standard webcharts library]() including: 

- Custom callback functions
- Default chart configurations
- Default chart controls

Several [examples]() using this framework are available. 

#Workflow

Steps to create a reusable wrapper using this library: 

1. Copy the boilerplate code to a new library.
2. Update the boilerplate files as needed for the specific graphic.
3. Compile/build the code to create a `wrapper.js` that is ready to use in standard ES5 javascript environments.
 - navigate to the root folder for your new library 
 - run `npm install`
 - run `npm run build`
4. (Optional) Compile/build the code to create a `cf-renderer.js` function that can be used in Rho's (soon to be publicly released) ChartFoundry environment. 
 - run `npm run build-chartfoundry`

#Boilerplate files

In addition to placeholders for the standard README.md and LICENSE.md files, this boilerplate library includes the following files which will be customized for each separate wrapper function:

- `package.json` - node.js configuration identifying external requirements and defining the build process
- `/src/defaultSettings.js` - json objects for providing default settings for webcharts `chart` and `control` objects. 
- `/src/on_____.js`- custom callback functions to be attached to webcharts `chart` objects
- `/src/wrapper_es6.js` - framework for the final wrapper function (written in ES6)
- `/src/bin/` (_optional_) - folder for any custom functions to be used in the wrapper. 
- `/src/chartfoundry/binding.js` (_optional_) - defines custom data mappings and settings for use in [chartfoundry]()

Two scripts and several utility functions are included for use in building the wrapper functions. These generally do not need to be modified. 
- `/scripts/rollup.wrapper.config.js` - combines the items above to create the reusable ES5 function in `wrapper.js`
- `/scripts/rollup.ch-renderer.config.js` (_optional_) - combines the items above to create [ChartFoundry]() renderer
- `/src/util` and `scr/chartfoundry/util/` - various utility functions for building the renderers

The build process combines those files to create: 
- `wrapper.js`
- `/chartfoundry/cf-renderer.js`

#Examples
Libraries built using this library as the base:
- [Adverse Event Timelines](https://github.com/RhoInc/se-ae-timelines/)
