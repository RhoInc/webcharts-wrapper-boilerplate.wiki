#Overview

This library provides boilerplate code for creating re-usable webcharts wrapper functions via [node.js](https://nodejs.org/). This boilerplate code extends webcharts to allow users to package together customized behavior beyond those available in the [standard webcharts library](https://github.com/RhoInc/Webcharts) including: 

- Custom callback functions
- Default chart configurations
- Default chart controls

Several [examples](#examples) using this framework are available. 

#Boilerplate files

In addition to placeholders for the standard README.md and LICENSE.md files, this boilerplate library includes files which can be customized for each wrapper function. Separate build processes and included for vanilla javascript and react.js. The following files are required for the vanilla javascript build:

- `package.json` - node.js configuration identifying external requirements and defining the build process
- `/src/defaultSettings.js` - json objects for providing default settings for webcharts `chart` and `control` objects. 
- `/src/on_____.js`- custom callback functions to be attached to webcharts `chart` objects
- `/src/wrapper.js` - framework for the final wrapper function (written in ES6)

And 2 additional files are used for the react.js build: 
- `/src/react/binding.js` - defines custom data mappings and settings for the react component
- `/src/react/Renderer.js` - entry point for building the react component. 

Users can also add any additional custom code in the `/src` folder.

Two scripts and several utility functions are included for use in building the wrapper functions. 

- `/scripts/rollup.wrapper.config.js` - combines the items above to create the reusable ES5 function in `wrapper.js`
- `/scripts/rollup.react.config.js` - combines the items above to create a react component

Various utility functions for building the renderers are saved in `/src/util` and `scr/chartfoundry/util/`. These generally do not need to be modified. 

The build process creates 2 compiled in the build folder files: 
- The final vanilla javascript file to be included in webpages is `.\build\yourRendererName.js`. It is generated using the files listed above with the `npm run build` command. 
- The final react file is `.\build\yourRendererName-react.js`. It is generated using the `npm run build-react` command. 

#Step-by-Step 

## Vanilla Javascript (Requires D3 and webcharts only)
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

## ReactJS (requires react, d3 and webcharts)

1. Complete steps 1 through 3 above. 
2. Update `./src/react/binding.js` to include all configurable properties. The boilerplate code already includes standard webcharts [configuration options](), so only custom options need to be added manually. 
3. Update ./src/react/Renderer.js, paying special attention to the `const shell` declaration
4. Run `npm run build-react` to compile/build the code to create `./build/yourRenderer-react.js` renderer. 
5. Create a sample react-based chart in a gist to make sure the new renderer is working as expected. 

Note: To facilitate compatibility with the [ChartFoundry]() environment the react component has the following properties by default:

 ``` javascript
        var props = {
          id: 'id',
          chartProperties: {}, 
          dataMappings: {},
          template: { chartProperties: {}, dataMappings: {}, controls: [] },
          data: data
        };
```

#Examples
Libraries built using this library as the base:
- [Adverse Event Timelines](https://github.com/RhoInc/se-ae-timelines/)
