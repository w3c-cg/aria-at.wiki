# 2019 Prototype Test Runner

**Note:** This documentation applies to the prototype test runner developed in 2019. A new runner is currently in development that will replace this one.

The runner is a [react-static](https://github.com/react-static/react-static) application. For local development, the files you will edit to modify the runner will be `static.config.js` in the root directory and the files under the `src` directory. The `static.config.js` gets all the information the website needs from the `tests` and `results` directories of this repository. If you need to change or add data the website consumes, that is where you look. Otherwise the pages are build from the javascript sources files in the `/src` directory.

For local development, do the following:
1. Clone the repository
2. Run `npm install`
3. Run `npm run start`
4. Point your browser to [http://localhost:3000/aria-at/](http://localhost:3000/aria-at/) (the trailing slash is necessary for local development, if someone could debug why that would be great!)

To debug the website published to gh-pages, you can run "npm run build" and look at the static website built under the folder `dist/`. The website is build assuming a base URL of `https://w3c.github.io` which you will have to update before you build if you want to serve the locally or at a different location.

# Test Review

We have a script to summarize all tests (the "test plan") for a APG design pattern in a single html document. These review pages are hosted on GitHub pages [here](https://w3c.github.io/aria-at/review-test-plans/).

If you want to review tests files you have added locally, then you can run the following script:

```
npm run review-tests
```

This script will produce HTML files in the directory `public/review`. Do not check these files in, as they are generated when the GitHub pages website builds after every new PR.

# Test files

If you would like to link to the tests available in the repository outside of the runner, you can do so for any test by adding the full path of the test from the root aria-at git directory to the gh-pages base url, for example:
[https://w3c.github.io/aria-at/tests/checkbox/operate-checkbox-interaction.html](https://w3c.github.io/aria-at/tests/checkbox/operate-checkbox-interaction.html)

The test files are designed to be able written, tested and editable separately from the react-static application. If you want to work on the files without the rest of the runner, you will need to run a server from the `/tests` directory in order to avoid cross-origin policies.

If you have python installed, do the following:
1. Navigate to the `tests` directory
2. Run: `python -m SimpleHTTPServer`
3. Point your browser to any test file: [http://localhost:8000/checkbox/operate-checkbox.html](http://localhost:8000/checkbox/operate-checkbox.html)

## Editing test files WHILE developing the runner locally

When the react-static application builds, it copies all the files from the `tests` directory into the react-static application public folder, and serves them from there.

When you edit a test and are running a react-static server locally, you will have to restart the react-static server to see those files change. When you merge a new test or modified test into master on the aria-at repo, however, the github page's react-static application is automatically re-built by travis so you will see those test changes immediately.
