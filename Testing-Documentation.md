# Jest (Unit Testing)
Unit testing should now be an integrated part of the development process. To test our JavaScript, we will be using [Jest](https://jestjs.io/docs). The biggest reason we chose jest as our unit tester was because it not only had an in-depth JS testing tool kit but because it had a code coverage option that can be used to increase the quality of code. The two main properties of Jest we will be focusing on are its testing capabilities and its code coverage report. To download Jest, all you need to do is follow the pipeline's download procedure.

## Test Creation
* Creating tests in Jest will be may come off as unnecessary, but it is a crucial step in the agile process as it allows us to not only ensure that functions do everything we intend for them to do (both seen and unseen changes) but in some cases, we can test to ensure that unforeseen consequences are not created. 
* If you are going to create tests, it might be useful to read into Jest's [testing documentation](https://jestjs.io/docs/en/getting-started) to best utilize the features Jest has. Generally, you only need to look at the first five pages in the Introduction section ([Getting Started](https://jestjs.io/docs/en/getting-started) to [Mock Functions](https://jestjs.io/docs/en/mock-functions)). The rest are generally for specified testing situations (though we will go into functions that manipulate the DOM later in the document).
* Ideally, there should be a single test file per JavaScript file. Additionally, there should be at least one test per function, though this might not be realistic, especially with functions that might be hard to test on their own. As long as each function can be shown to work properly, that should be good enough.
* Each testing file should be located in the `./tests` folder in the repo.
* For each branch, there should be a test suite that is dedicated to testing any files, functions, and classes which that branch is creating/modifying. During pull requests, GitHub Actions will run all the tests found in the branch. Reviewers should ideally not accept the pull request if the tests fail or if there is low code coverage. However, if it is understood that there is an issue with the test itself and the branch needs to merged into main, then reviewers can ignore the automated test results.

## Running Tests
To run a jest test:
1. In Visual Studio Code, open the terminal (`` Ctrl+Shift+` ``).
2. Execute `npm run test` into the console. This will run all the tests in the repo (ideally, they should be all located in `./tests`). This will return the test results as well as coverage of the code in all the files that are tested. 

## Jest Code Coverage
Code coverage per file can vary, though ideally, we want to strive for 100% test coverage in each JavaScript file, though this might not be realistic, so we should settle for at least 80% in total. The code coverage is shown when the test is completed, so this can be viewed locally when the user runs a test. It can also be viewed in pull requests inside the automated unit test. A quick coverage report shows up whenever you run a jest test, but if you wish to view the HTML version of the coverage report, it can be found at ``./coverage/lcov-report/index.html`` you can run ``npm run testCov`` in the command line, or, if you already ran a test, you can simply run ``npm run cov``
## FAQ
### Should You Simulate the Browser in Testing?
Usually, in Jest, you are testing functions that give a discrete return that can be tested. In these instances, it would be best to test the function on its own. Additionally, if you are dealing with custom components, it might be easier to just create that component in a vacuum and test the functions of that component. However, it might be useful to simulate the environment for when functions directly manipulate the DOM (i.e. if there is a button that has the function of creating text on the website, it might be hard to test that not only the button does some function on click, but that the function affects components in the DOM). In this case, the best solution for testing these items would be [simulating the browser](https://jestjs.io/docs/en/tutorial-jquery). In short, this is when you simulate the DOM environment as if you were in the browser itself (if it helps, think of it as a way of simulating the functionality of a browser in the test). To test functions that manipulate the DOM, you first set up the document body's HTML. Then, you can set up the functionality of the DOM in a test that you wish to test. Finally, you can simulate user actions that would trigger what you are testing and test to see if both the trigger works properly and that the function manipulates the environment as intended.
TL;DR - If the function does not directly manipulate the browser's DOM, then it is fine to do regular testing on it. However, if it manipulates the DOM, it would be recommended to simulate the browser to test the function. Additionally, it might just be better to test a function that interacts with the DOM by using Cypress, though doing so might reduce overall code coverage.

### How to test events?
In Jest, you may into functions which are ran from events, meaning they take an event as a parameter. To test these types of functions:
1. get(or create) the object which has the function under an event listener. For example, if you wanted to test a button, you can grab/mock that button.
2. Create an event with the parameter of what type of event triggers the event listener (i.e. if you have an event listener listening for a 'click' event, create an event like ``const clickEvent = new Event('click');``.
3. Based on what properties the function grabs from the event, define those properties into your event. For example, if you needed the target item of the click from the clickEvent, run:
```
Object.defineProperty(clickEvent, 'target', {
  writable: false,
  value: someValue,
});
```
4. Finally, dispatch the event:
```
button.dispatchEvent(clickEvent);
```
### I keep getting ``Unhandled error`` when running tests, but works fine in browser
Usually this is because there is something in the code which the browser may view as fine, but JEST may see it as null, so if you try to get a property off a null item in the loading of a script, it may throw this error at you. The best method to combat this so far is simply comment out the code and incrementally add the code back in to find what line of code is causing the error. Usually the culprit is trying to grab a property of a null variable, so you could try and mock that object, though this may not always work.
# Cypress (E2E Testing)
E2E testing simulates user interaction with the website. Its best usage in testing is to ensure that the browser's DOM acts in a way that is appropriate and expected based on the user's series of actions. [Cypress](https://www.cypress.io/) will be the E2E testing tool which our group uses. A quick tutorial of Cypress can be found [here](https://docs.cypress.io/guides/core-concepts/introduction-to-cypress.html#Cypress-Can-Be-Simple-Sometimes). Cypress should be used not only to test basic user interaction but should be used to test major edge cases, which can help with finding, reproducing, and catching bugs/errors.

## Set up Live Server
* Before starting Cypress testing, be sure to set up and run Live Server on VSCode. Instructions on how to do this in VSCode;
  1. Go to **File -> Preferences -> Settings -> Extensions -> Live Server Config**
  2. Go into the settings file found here.
  3. Add the following line in the brackets: ``"liveServer.settings.port": 5501``

  4. Save changes
  5. Finally, to open the live server, click on the bottom left  of VSCode the button which states ``Go Live``.
## Test Creation
* To create a test in Cypress, you should do the following:
  1. Go to `./cypress/implementation/`. 
  2. Create a folder which will contain the testing files you will create. Generally, there should be one folder for each major item being tested. 
  3. Create a JavaScript file with a name that explains what is going to happen.
* Each test should be encapsulated inside a `describe` As such:
```
describe('Description of sub-group of tests', () => {
  it('Description of test', () => {
    // Test goes here
  });
});
```
* Generally, each describe should have a `beforeEach` function which should make cypress visit the website. Additionally, if you use the `cy.clock()` functionality at any point (including `cy.tick()`) you should also set up the clock before visiting! The code generally should be: 
```
beforeEach(() => {
  // Only set up the clock if you use cy.tick()!
  cy.clock(new Date());
  cy.visit('http://127.0.0.1:5501/PATH/TO/HTML');
});
```
## Running Tests
To run a Cypress test:
1. In Visual Studio Code, open the terminal (`` Ctrl+Shift+` ``).
2. Execute `npm run cypress-ui` into the console. This should open up a new window.
3. Inside the window on the left-hand side there should be a series of tests
4. Click on the test you wish to run. Google Chrome should now open and show your test running on the website.
## FAQ
### How to get items from the shadow DOM?
Since we are working with shadow DOMs, it might be important to know that getting an item in a shadow DOM is not as easy as just running the `get` function, but it isn't too hard either. To get an object in the shadow DOM, you need to first get the element that has the shadow DOM and then run `shadow()` on it. This will return the shadow DOM as an element. For example, lets say I have a list with id 'list' and it has a shadow DOM which has an item with the id 'item' to get the item, I would run:
```
cy.get('#list').shadow().find(#item);
```
## The Clock Issue
Right now there is currently a substantial issue which we are facing when dealing with Cypress tests on the command line and on GitHub actions. Currently our system calls cy.clock() before visit the website. The result of this is that time freezes and can only be moved forward with cy.tick(). This helps us to speed up our testing process especially for the Timer process by allowing us to tick through the 15 minutes that it would take to have the clock complete. However, a nuance with our timer system is that when the timer ends, a `setTimeout()` is called to be triggered in 2 seconds. We hoped that one could simply tick another 2 seconds to skip this buffer time. On the UI version of Cypress, this works well and good, but when running it on the CLI or on GitHub Actions, the function which calls the `setTimeout()` is triggered in the tick, but ticking any amount forward does not trigger the `setTimeout()` itself. It is hypothesized that the `setTimeout()` is waiting for 2 actual seconds to pass and does not consider the tick() to be some passage of time. However because the clock was called, time is frozen, so no amount of waiting will fix this. The solution to fix this is rather hacky, but for now it seems to be the only way, which is to restore the clock to allow for the natural passage of time, wait for 2 seconds, and then re-enable the clock. This system works on the CLI and GithubActions but does not work on the UI, so one must have both systems in place to get the buffer to correctly work.  
**TL;DR**: Instead of running just this:
```
// Tick 15 minutes to skip through the work session
cy.tick(1500000);
// Tick 2 seconds to skip the buffer
cy.tick(2000);
```
You need to run this:
```
// Tick 15 minutes to skip through the work session
cy.tick(1500000);
// Tick 2 seconds to skip the buffer for cypress UI testing
cy.tick(2000);
// End clock, wait for 2 seconds, and re-enable clock to simulate 2 second
// tick for the CLI/Action testing
cy.clock().invoke('restore');
cy.wait(2000);
cy.clock(new Date());
```
# Note
This doucmentation was inherited from the [Team 27 Wiki](https://github.com/Zihaokong/cse110-w21-group27/wiki/Testing-Documentation)