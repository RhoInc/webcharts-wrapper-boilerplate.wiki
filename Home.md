#Overview

This library provides boilerplate code for creating re-usable webcharts wrapper functions via [node.js](). This boilerplate code extends webcharts to allow users to package together customized behavior beyond those available in the [standard webcharts library]() including: 

- Custom callback functions
- Default chart configurations
- Default chart controls

Several [examples]() using this framework are available. 

#Workflow

To create a reusable wrapper should follow these steps: 
1 - Copy the boilerplate code to a new library
2 - Customize the boilerplate code for the specific graphic
3 - Compile/build the code to create a `wrapper.js` that is ready to use in standard ES5 javascript environments.
4 - (Optional) Compile/build the code to create a `cf-renderer.js` function that can be used in Rho's (soon to be publicly released) ChartFoundry environment. 

#Boilerplate components

In addition to standard README.md and LICENSE.md files. The boilerplate code includes the following standard files which will be customized for each separate wrapper function:

- `package.json`
- `/src/defaultSettings`
- `/src/on_____.js`
- `/src/wrapper_es6.js`
- `/src/bin/` 
- `/chartfoundry/binding.js` 

The build process combines those files to create: 
- `wrapper.js`
- `/chartfoundry/cf-render.js`

#Examples
Several reusable functions have been built using this library as the base:
- Ex1
- Ex2
- Ex3