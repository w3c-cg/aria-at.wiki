### Setup process
1. Clone the repository
2. Run `npm install`

### Building a local version of a test plan

After creating or changing test plan files, to build a local copy that you can review and test in your browser, run the build command:

```
npm run build --testplan=TESTPLAN_DIR_NAME
```

Where TESTPLAN_DIR_NAME is the name of the directory containing the test plan. Note that it is just the name of the directory, not the path or a portion of the path.

For example:

```
npm run build --testplan=checkbox-tri-state
```

Notes:
1. The build script was written before the "tests" directory contained subdirectories for 'apg', 'aria', and 'html', so the script's inability to process paths as a test plan parameter could create collisions in the future if test plan directory names are not unique.
2. If you omit the test plan directory parameter, all test plans will be built. The downside of building all plans is that it can take a long time and will generate a lot of terminal output, most of which will be irrelevant.

### Reviewing a local copy of a test plan

After building a local copy of a test plan, to review it, open the 'build/review' directory, locate the HTML file with a name that matches the test plan name, and open it. Example:

```
build/review/apg/checkbox-tri-state.html
```

Note: If you have done a major refactor of a test plan, it is sometimes necessary to manually delete the test plan files in 'build/tests/' before running the build command.

### Building and reviewing the changes on Github

If you would prefer to skip building the pages manually and/or share the tests with another colleague you can do the following:
1. Commit and push the changed test data files to GitHub
2. Open a draft pull request. Github actions will automatically generate the test and review files and commit them to your branch. And prefix your PR with a link to review those changes.