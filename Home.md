#Overview

This library provides boilerplate code for creating re-usable webcharts wrapper functions via [node.js](https://nodejs.org/). This boilerplate code extends webcharts to allow users to package together customized behavior beyond those available in the [standard webcharts library](https://github.com/RhoInc/Webcharts) including: 

- Custom callback functions
- Default chart configurations
- Default chart controls

Several [examples](#examples) using this framework are available. 

#Boilerplate files

In addition to placeholders for the standard README.md and LICENSE.md files, this boilerplate library includes the following files which will be customized for each separate wrapper function:

- `package.json` - node.js configuration identifying external requirements and defining the build process
- `/src/defaultSettings.js` - json objects for providing default settings for webcharts `chart` and `control` objects. 
- `/src/on_____.js`- custom callback functions to be attached to webcharts `chart` objects
- `/src/wrapper.js` - framework for the final wrapper function (written in ES6)
- `/src/react/binding.js` (_optional_) - defines custom data mappings and settings for use in [chartfoundry]()
- Users can also add any additional custom scripts to the `/src` folder.

Two scripts and several utility functions are included for use in building the wrapper functions. These generally do not need to be modified. 
- `/scripts/rollup.wrapper.config.js` - combines the items above to create the reusable ES5 function in `wrapper.js`
- `/scripts/rollup.ch-renderer.config.js` (_optional_) - combines the items above to create [ChartFoundry]() renderer
- `/src/util` and `scr/chartfoundry/util/` - various utility functions for building the renderers

The build process combines those files to create: 
- `wrapper.js`
- `/chartfoundry/cf-renderer.js`

#Step-by-Step 

Steps to create a reusable wrapper using this library: 

1. Create a github library and copy the boilerplate code.
2. Update the boilerplate files.
  - Update `package.json` - Update project name, version and description. Update file names throughout. 
  - Update `readme.md ` - Give a brief description of your project and link to the wiki. 
  - Update `/scripts/rollup.wrapper.config.js` with the proper library name.
  - Update `./src/default-settings.js` - Provide a default settings object, default inputs for the controls, and any standard mappings (or leave them blank). 
  - Add custom callbacks using the `on_____.js` files (or leave them blank)
  - Update `wrapper.js` - Check to make sure the controls behaviour is correct. There are lots of other advanced customizations you can make here as well. 
3. Compile/build the code to create a final script that is ready to use in standard ES5 javascript environments.
 - navigate to the root folder for your new library 
 - run `npm install`
 - run `npm run build`
 - your new .js file, with the name specified in `package.json, will be created in the `./build` folder
4. Create a sample chart in a gist to make sure the new renderer is working as expected. 
5. _(Optional)_ Create a stand-alone react.js module along with an example 
  - Update `./src/react/binding.js` to include all configurable properties. The boilerplate code already includes standard webcharts [configuration options](), so only custom options need to be added manually. 
  - Run `npm run build-react` to compile/build the code to create `./build/yourRenderer-react.js` renderer. To facilitate compatibility with the [ChartFoundry]() environment the react component has the following properties by default:

 ``` javascript
        var props = {
          id: 'id',
          chartProperties: {}, 
          dataMappings: {},
          template: { chartProperties: {}, dataMappings: {}, controls: [] },
          data: data
        };
```
 - Create a sample chart in a gist to make sure the new renderer is working as expected. 
 
6. _(Optional)_ Test the chart in ChartFoundry

#Examples
Libraries built using this library as the base:
- [Adverse Event Timelines](https://github.com/RhoInc/se-ae-timelines/)
