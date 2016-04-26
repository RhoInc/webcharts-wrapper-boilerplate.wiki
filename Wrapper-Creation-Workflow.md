#Process to Create Wrapper Functions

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
3. Update `./src/react/Renderer.js` paying special attention to the following points.
  - Update the `describeCode()` function to use the proper function name and reference any additional dependencies. 
  - Update the `const shell` declaration (around line 33) to match the basic structure of your settings object. 
  - Update the 
  - Udpate hte 
3a. Update `.src/react/util/reactTemplate.js` 
  - Line 5: Update `ReactYourProjectName` to match your project name?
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
