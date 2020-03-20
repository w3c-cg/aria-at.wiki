**Note:** This page should probably be merged with [How to contribute tests](How-to-contribute-tests).

Contribute tests for new design pattern:

1. Write tests in excel sheet according to template excel sheet. This excel sheet should be located at: `tests/design-pattern/data/test-spreadsheet.xlsx`
2. Write `setupScript` javascript function in javascript files, located at: `tests/design-pattern/data/js`
3. Run script which will take the xlsx file and produce the tests files, at-commands.mjs file and a test plan summary HTML page. 
4. Check in files.

Contribute tests to existing design pattern, or edit tests:

1. Clone repo, open excel sheet of tests, edits or add tests.
2. Edit or add `setupScript` javascript files.
3. Re-run script.
4. Check in files.
