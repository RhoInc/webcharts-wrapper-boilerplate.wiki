#Process to Update Wrapper Functions

1. Create a branch for the new feature
2. Update files in the `/scr` as needed to add new functionality
3. Update versions in the following locations:
- `package.json`
- `./src/chartfoundry/util/renderer.js`
4. Build new versions of the renderers in the branch.
5. Test the new functionality.
6. Pull the branch in to the master branch.
7. Test that the existing examples (gists) still work.
8. Consider updating a gist or creating a new one to demonstrate new functionality.
9. Tag/Release the new version. 
10. Upload a versioned copy of the current build to `https://graphics.rhoworld.com/src/`
11. Publish the library to NPM. See [here](https://github.com/RhoInc/webcharts-wrapper-boilerplate/wiki/Wrapper-Creation-Workflow#phase-3---publish-to-npm-rho-specifi) for details.
12. If the wrapper is used in ChartFoundry, make an new feature branch and test the updated renderer there. 

