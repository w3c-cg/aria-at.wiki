## About this page

This page provides definitions for terms with special meaning in the ARIA-AT project.

Terms are organized into categories under level 2 headings. Each term is a level 3 heading. The organization is not strictly alphabetical so that someone who wishes to learn ARIA-AT lingo can read the page and gain some understanding without a lot of jumping around.

To reference terms from other pages in this wiki, use markdown syntax:

~~~
[[TermYouWantToReference|Glossary#TermInLowerCaseWithSpacesReplacedWithHyphen]]
~~~

Example:

~~~
This sentence includes a reference to [[test plan|Glossary#test-plan]].
~~~


## ARIA-AT Testing Model Terms

### Assertion

Statement of an expected behavior for an assistive technology.

Specifies an assistive technology behavior that is expected because a given accessibility semantic exists in a given context. For example, specifies how a screen reader is expected to behave when reading an element that has the checkbox role.

### Assertion Priority

Specifies whether an assertion is “must have” or “optional”.

### Expected User Setting

Specifies a non-default user setting that needs to be set in an assistive technology  in order to perform a test, i.e., to perform a given user task. The default assumption for all assertions is that the assertion should be met when the assistive technology is configured with its defaults. If a test requires a deviation from the default configuration, the expected user setting must be specified.

### Test

Defines a user task for a test case, the commands that are used to perform the task, and the assertions that need to be satisfied for successful completion of the task. A test defines the specific commands used for each assistive technology that will be tested using the test.

Each assertion has a priority and optionally an expected user setting.

That is, given an implementation of an ARIA design pattern (a test case), the test specifies a task for a tester to complete and the assertions that need to be tested after completing the task. For example, given a checkbox, read the checkbox and then test that it's role, name, and state are correctly conveyed. Note that a screen reader may provide multiple commands that read a checkbox. So, a test includes a list of commands for the tester to test.

### Test Plan

The set of tests that apply to a test case. A test plan covers all tests necessary for the test case widget to be fully supported by a certain kind of assistive technology, e.g., screen readers.

A test plan includes all tests for a particular implementation of an ARIA design pattern. A plan covers all AT currently supported by the project, e.g., all tests for all AT for the grouped checkbox example.


### Test Plan Run

A run of a test plan for a specific browser/AT combination, e.g., run the checkbox test with JAWS and Chrome.

## Working Mode Process Terms

### Draft Test Plan

A test plan containing tests that are in the process of being developed.

### Candidate Test Plan

A test plan deemed by the community group to be ready for review by assistive technology developers and the wider accessibility community.

### Recommended Test Plan

A test plan that has been reviewed by assistive technology developers and deemed ready for producing data that is ready to publish.