# Overview
Our pipeline currently enforces linting/styling guidelines at pre-commits with [ESLint](https://eslint.org/) & [Prettier](https://prettier.io/). At pushes and pull requests, code quality is ensured via unit testing with [Jest](https://jestjs.io/). Additionally, [Cypress](https://www.cypress.io/) is ran on every push and pull request to test E2E. The pull request also creates a staging site on Firebase to show the website itself. User testing should be done here as a final precaution to see if any issues from cypress or JEST was missed, which is does using the workflow [minification-and-deployment](https://github.com/cmwall0605/cse112-sp22-group8/blob/main/.github/workflows/minification-and-deployment.yml). For pull requests to be accepted and merged into main, one reviewer needs to review the code, preventing main from being directly pushed to. The only case where main is directly pushed to is to update the workflow of the CI/CD pipeline directly or to add documentation. After the merge, the document is minified to decrease the size of the documents the user needs using [auto-minify](https://github.com/marketplace/actions/auto-minify) and deployed to the Firebase server using the workflow [minification-and-deployment](https://github.com/cmwall0605/cse112-sp22-group8/blob/main/.github/workflows/minification-and-deployment.yml). It finally automates documentation with [JSDoc](https://jsdoc.app/), automatically creating the Code Documentation page on the wiki.
# Pipeline Download & Installation
Be sure to go through this before going to the other download instructions
1. Clone the repo
   ```sh
   git clone https://github.com/cmwall0605/cse112-sp22-group8.git
   ```
2. Download [Visual Studio Code](https://code.visualstudio.com/download)
3. In Visual Studio Code, download the following extensions:
   * [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
   * [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
   * [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)
4. Go to the repository that has the project; make sure that the following files were taken from the git repository:
   * `package-lock.json`
   * `package.json`
5. Open up a new terminal in Visual Studio Code  (Terminal > New Terminal or `` Ctrl+Shift+` ``)
6. Update NodeJS from the [website](https://nodejs.org/en/download/) using the LTS version.
7. Update npm via command in the terminal.
   ```sh
   npm install -g npm
   ```
9. Install all of the project packages via
   ```sh
   npm install
   ```
13. If successful, you will now have a `node_modules` folder.
14. Afterwards, set up the project by running the set up command in your terminal.
    ```sh
    npm run setup
    ```
    If on Windows run instead
    ```sh
    npm run setup-windows
    ```
    If successful, you will now have a `.husky` folder and a `.eslintrc.json` file in the root directory.

# Linting/Styling Documentation
In this project, we are using [ESLint](https://eslint.org/) and [Prettier](https://prettier.io/). ESLint was used as a way to set up a modular linter, meaning ESLint could have plugins that would let it play nice with other tools such as Prettier and Jest. Prettier is a way to enforce an opinionated code formatter to create homogeneity in the code, with [Airbnb](https://github.com/airbnb/javascript) styling as the default. This is because, after some research, this has become the de facto default styling guide for JavaScript. If the styling conflicts with the goals of our project, we can always change them when met with issues, but otherwise, it would have been arbitrary to start with any styling guide, so we just chose the most popular one.
## Usage
* You should see a series of errors and warnings when you open any js file in the source file when there is an issue found by the linter. It is recommended to fix any errors and warning in code before staging the file to be committed.
* If however, you miss an error, this is okay, as Husky is set up so that every time you stage any JavaScript code, there will be an attempt to fix any conflicts with the styling guide on commit. However, this may sometimes cause errors
   * For example, if you change a file and the only change is something along the lines of `'foo'` to `"foo"`, the pre-commit hook will revert it back to the single quote, but because the file now has no changes, Husky will throw an error.
* You can also view errors in ESLint by opening the problems tab (View > Problems or `Ctrl+Shift+M`).

# Documentation Automation Documentation
[JSDoc](https://jsdoc.app/) is being used as an automated way of creating documentation. This is because not only does it allow for an easy way to implement automation documentation (via commenting functions and classes) but also allows for type checking parameters and returns via the comments.
## Usage
* To create documentation on any part of the code, put the following comment on top of the portion of code (usually a function or class) that you wish to document:
    ```
    /**
     * Description of the code below.
     * @parameter {*} a this is a parameter named a that has no strict type.
     */
    ```
* In the comment, there are many @ tokens which can be used to signal something to the document generator like parameters, what the function returns, etc. Info on this can be found [here](https://devhints.io/jsdoc).
* You should be able to create and view markdown documentation of the code in the source. To generate the non-markdown documentation locally, first ensure that there is a "docs" folder in the repository. If there is no, create a folder titled `docs`. After that, run `npm run doc`. This will generate website documentation that can be used to keep track of what's what in the source folder in terms of JavaScript.
* However, the GitHub repo will not have this website version of this documentation. Instead, the documentation will be converted into Markdown so that it can be stored in the wiki. Whenever there is a successful merge on the main, [GitHub Actions](https://github.com/cmwall0605/cse112-sp22-group8/actions/workflows/document-generation.yml) will create documentation of the modified source file and post it to the Wiki under the [source](https://github.com/cmwall0605/cse112-sp22-group8/wiki/source) page.

# Unit Testing Documentation
[Jest](https://jestjs.io/) is being used as the standard unit tester for the project. Jest is being used as it not only has an in-depth testing tool kit, but it also allows us to see the code coverage of the testing.
## Usage
* To test a file, the functions that the tester wishes to test should be exported. To export functions from a file, place this snippet of code at the end of the file in question:
   ```
   // note, in this case, the functions foo and bar, which are in the file, are being exported to be tested in the test file.
   module.exports = {foo, bar};
   ``` 
* All tests created should be created in the `./__tests__` folder. There should be at least one test file per JavaScript file in the source file. Each test file should start off with the code snippet:
   ```
    // note, in the filename, exclude the .js; additionally, the array of functions should be the same as the array of functions created in the export code in the file being tested
   const {foo, bar} = require('../source/file-name');
   ```
* To get more in-depth on how to create a test, read the testing documentation.
### Unit Testing Locally
To run Jest locally, run `npm run test` in the terminal. This will run all the tests found in the repository (ideally they should all be in the "tests" folder). In the terminal, it will show all the tests which succeed and failed and then will return the code coverage of each file tested.
### Unit Testing On Push/Pull Request
On push and pull request, [GitHub Actions](https://github.com/Zihaokong/cse110-w21-group27/actions/workflows/continuous-integration.yml) will run all the tests and return if the tests were successful or unsuccessful. The reviewers can still push to the main if they think this is a mistake, but they should generally respect the unit tests and the code coverage reported.

# E2E Testing Documentation
[Cypress](https://www.cypress.io/) is being used as the standard E2E test tool for the project as it allows for in-depth well-visualized tests which allow us to simulate what the user can do on the website.
## Usage
* Before starting Cypress testing, be sure to set up and run Live Server on VSCode. Instructions on how to do this in VSCode;
  1. Go to **File -> Preferences -> Settings -> Extensions -> Live Server Config**
  2. Go into the settings file found here.
  3. Add the following line in the brackets: ``"liveServer.settings.port": 5501``
  4. Save changes
  5. Finally, to open the live server, click on the bottom left  of VSCode the button which states ``Go Live``.
* Generally, all testing suites should be located inside './cypress/implementation/{TEST_SUBGROUP}', where TEST_SUBGROUP is the folder which will contain the tests you are currently working on.
* To get more in-depth on how to create an E2E test, read the testing documentation.
### E2E Testing Locally (UI)
1. run `npm run cypress-ui` in the terminal. 
2. This will open a window which will, first ask for what type of testing you will be doing. In our case we are using Cypress for E2E testing, so select that option. 
3. It will then ask for which browser to test in. Typically we choose Chrome since that is the most common browser platform, but any will do.
4. Finally you will be presented with all the tests found in the folder `/tests/cypress/integration`. You can now select a test suite to run it.
### E2E Testing Locally (CLI)
1. run `npm run cypress-test` in the terminal.
2. This will in turn run all the tests found in the folder `/tests/cypress/integration` automatically on a headless Electron browser.
### E2E Testing On Push/Pull Request
Cypress E2E automatically occurs on push via [GitHub Actions](https://github.com/cmwall0605/cse112-sp22-group8/actions/workflows/e2e-test.yml)

# Staging Documentation
On Pull request, a staged version of the pull request is deployed on Firebase and posted on the pull request to be viewed. Typically this is meant as a final way to check that the pull request from a user point of view is fine and breaks nothing. This is because Jest and Cypress might often miss something which would otherwise ruin the user experience.
## Usage
The staging occurs on pull request via [GitHub Actions](https://github.com/cmwall0605/cse112-sp22-group8/blob/main/.github/workflows/firebase-hosting-pull-request.yml)

# Issue, Pull Request, and Project Board Documentation
When some issue needs to be addressed, it should first have an issue created in the issues section of the GitHub repository. This issue should be given a level of difficulty as well as a priority value. It should then be attached to the project board. After that, when someone picks an issue to approach, they should first move the issue in the project board from "Not Started" to "In Development". Additionally, if a branch is created to solve this issue, it must follow this naming convention "#-desc-of-issue", where the title would be a very short description of the issue. If a test is finished in development, but still being tested, then it should be thrown into the "In Testing" category of the project board. Once testing is finished, then a pull request should be created to merge the solution of the issue. If the issue did not involve a branch, then the issue should be thrown in the completed section of the project board. However, if a branch was created, then a pull request should be made. That pull request should have the issue it is associated with linked and the issue should be moved to the "In Review" Section of the project board. If the pull request is rejected, then it should be moved back to either "In Development" or "In Testing" based on why it was rejected. If it was accepted, then it should be moved to the "Finished" section of the project board. The issue should automatically be closed once the pull request it is linked with is successful. In any event where the issue is determined to be not necessary, it should be closed and thrown in the "Deprecated" section of the project board.

# Minification Documentation
[auto-minify](https://github.com/marketplace/actions/auto-minify) is the GitHub Action which is being used to decrease the size of the source files for the website so that the user does not need to load in as much to get on the website. All JS and CSS files in source are minified and sent to a seperate branch, gh-pages, which is used to host the website.
## Usage
auto-minify automatically occurs on push via [GitHub Actions](https://github.com/cmwall0605/cse112-sp22-group8/actions/workflows/minification.yml)

# Deployment Documentation
For this project, the web app is hosted on [Firebase](https://firebase.google.com/). On every push to main, the minified contents of the website are deployed to the site. It is important that `.firebaserc` and `firebase.json` are in the source file on deployment as that is what is used to configure the deployment of Firebase.
## Usage
The deployment occurs on push via [GitHub Actions](https://github.com/cmwall0605/cse112-sp22-group8/actions/workflows/minification.yml)

# Note
CI documentation section inherited from [Group 27 Wiki](https://github.com/Zihaokong/cse110-w21-group27/wiki/Pipeline-Documentation)