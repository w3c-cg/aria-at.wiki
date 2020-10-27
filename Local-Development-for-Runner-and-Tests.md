This is the setup process:
1. Clone the repository
2. Run `npm install`
3. Make changes to the test data

If you wish to review and build the changes locally you can do the following:
4. Rebuild the changes to the tests with `yarn create-all-tests`
5. Rebuild the changes to the review pages with `yarn review-tests`
6. Run a local server with `python -m SimpleHTTPServer`
7. Point your browser to [http://localhost:8000/](http://localhost:8000/)
8. Navigate to the relevant test changes to review

If you would prefer to skip building the pages manually or share the tests with another collegue: 
4. Commit and push the changed test data files to github
5. Open a draft pull request. Github actions will automatically generate the test and review files and commit them to your branch. And prefix your PR with a link to review those changes. 