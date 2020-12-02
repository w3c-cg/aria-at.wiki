**Note:** These instructions are incomplete and may change a bit in the near future.

Please provide questions/feedback for these instructions in [issue 18](https://github.com/w3c/aria-at/issues/18).

# What kinds of tests are we writing?

The ARIA-AT test suite aims to give web authors the ability to confidently create fully accessible websites by summarizing which ARIA attributes and roles are supported across all assistive technologies. To meet this goal, test authors must keep in mind both assistive technology users, as it is their experience we are aiming to summarize, and web authors, as web authors will be consuming the results of these tests and adjusting their code accordingly. The tests will also be written against the ARIA Practices Guideline's [example widgets](https://w3c.github.io/aria-practices/examples/index.html) in order to be able to display relevant support information side-by-side with best-practice examples of interactive web widgets.

Each ARIA-AT test describes a realistic interaction that a user might perform on an example widget. As a result, these tests do not test a single attribute or role in isolation, but instead a test a common combination of attributes and roles.

ARIA-AT tests must be generic. Tests are written in terms that can be used to describe the interaction of a user who uses any screen reader technology. For this iteration of the project, we are writing tests specifically for the screen readers Jaws, NVDA and VoiceOver. In the future, we intend to further generalize these test to apply to other assistive technologies.

# How to contribute tests

If you are writing tests for a new or untested example widget, you should first write a "test plan". A test plan is a comprehensive list of tests that should be written. For this test suite, a test plan is a list of all realistic interactions a user might have with the example widget. After you have this list, you can write tests for each interaction in the appropriate format.

## Select a test plan to work on

See the [Test Plan Workflow](https://github.com/w3c/aria-at/projects/1) project board for which test plans are in progress and which are in the backlog.

If you want to pick up something in the backlog, [file a new issue for it](https://github.com/w3c/aria-at/issues/new?labels=tests&template=test-plan.md&title=Create+tests+for+APG+design+pattern%3A+%5BTEST+PLAN%5D) and edit the card in the project board to link to the new issue.

Review the [process in the working mode document](https://github.com/w3c/aria-at/wiki/Working-Mode#process) -- the columns in the project board correspond to steps in the process.

## Outline all interactions to test in a test plan

When writing the test plan, answer the following questions:

### 1. What are the ways user will interact with this widget?

A widget can be comprised of one or more interactive parts (such as a menubar full of menuitems that control submenus with more menuitems). For each part of the widget, list all possible interactions. There are categories of interactions that apply to all widgets, such as:

1. User navigates to the widget (or a part of the widget)
2. User changes the state of the widget (or a part of the widget)
3. User navigates through a set of items or past the boundary of a group of items.

### 2. What information should be communicated to the users by the assistive technology as a result of each interaction?

Here are some examples of information that should be communicated for the previous interaction categories:

a. User navigates to the widget (or a part of the widget)

Consider: What should the assistive technology communicate after the user navigates to the widget? List all of the information that the screen reader should provide to the user, such as:
- Roles
- Accessible Name
- Attributes
- Instructions for using the widget

b. User changes the state of the widget (or a part of the widget)

Consider: What should the assistive technology communicate after the user operates or changes the state of the widget, such as checking a checkbox or opening a submenu? List all of the information that should be provided, such as:
- Changes of state
- Further instructions

c. User navigates through a set of items or past the boundary of a group of items.

Consider: What should the assistive technology do after the user navigates through items of the widget, such as items or a tree, menu or grouped form elements? List all of the information that should be provided, such as:
- The boundaries of groups should be expressed when navigating between items in the widget
- The location of an item within a set of an item should be communicated as a user navigates through the items in a widget.

### 3. When exactly should that information be communicated?

Each interaction should be thought of as a single key command performed by a user using an assistive technology. Do not think of the test as a series of steps, but as a single step. If the interaction requires action from the user to get the widget into the proper state before the interaction (for example, opening a submenu to navigate to a submenu’s item) then these steps are part of the “set up” for the test. For this test plan, think only of the exact key command that should trigger the AT behavior you are aiming to observe? The answer typically that multiple different commands can be used to perform this interaction. For example, if the user interaction is "navigating to a checkbox", there are multiple ways that navigation can be performed. The user can read the next line with the down arrow in [reading mode](https://github.com/w3c/aria-at/wiki/Screen-Reader-Terminology-Translation#Reading_Mode), or tab through tab indexed items in [interaction mode](https://github.com/w3c/aria-at/wiki/Screen-Reader-Terminology-Translation#Interaction_Mode).

For this step, test writing requires deep familiarity with all the screen readers this test applies to. If you are writing a test but are only familiar with one screen reader, you should seek out users of other screen readers to help write the list of commands for this interaction for other screen readers.

### 4. Which roles and attributes help supply information conveyed by the AT during this interaction?

After writing your list of tests, list every role and attribute (either implicit or explicit) that is used by the AT to describe the widget to the user. By the end of your test writing for a widget, there should be at least one test for each attribute used within the widget.

## Encode each interaction into a test

Contribute tests for new design pattern:

1. Create a new folder for the test plan (replace "design-pattern" with something else): `tests/design-pattern/`
2. Copy `tests/checkbox/data` to `tests/design-pattern/data`
3. Change the csv files. The information in these files is documented below.
4. Write `setupScript` javascript function in javascript files, located at: `tests/design-pattern/data/js`
5. Run `node scripts/create-tests.js tests/design-pattern`

Contribute tests to existing design pattern, or edit tests:

1. Clone repo, open excel sheet of tests, edits or add tests.
2. Edit or add `setupScript` javascript files.
3. Re-run script.
4. Check in files.

### `commands.csv`

#### `testId`

The test id. Multiple rows can have the same `testId`, e.g. if they vary on `mode`

### `task`

The `task` value is a human-readable string. The content of the string is a generic description of an action a user takes in the form of `<action> <noun>`, such as "operate checkbox" or "navigate to menuitem" or "navigate through checkbox group".

The `task` string is used as a key to find the set of specific AT commands a user should perform during the execution of the test. These are the sets of the commands that constitute the answer to the question "When will this information be communicated" described in step one of test writing above. It is possible that the same `task` string will used for more than one tests you write for a single widget (for example, if you are testing navigating to a menuitem in a menubar and navigating to a menuitem in a submenu, the task in both cases will be "navigate to menuitem"). In general, all tests that should be performed using the same set of commands should have the same `task` string.

### `mode`

The `mode` value is a list of one of [screen reader modes](https://github.com/w3c/aria-at/wiki/Screen-Reader-Terminology-Translation#desktop-screen-reader-terms).

### `at`

A key for an assistive technology that is listed in `tests/support.json`, e.g. `voiceover-macos`.

### `commandA` through `commandF`

Keyboard command sequence related to executing the task using key codes in [resources/keys.mjs](https://github.com/w3c/aria-at/blob/master/tests/resources/keys.mjs).  Each cell is a step in the sequence and only one key code in each cell.  The first cell must contain a key code, unused cells should be empty.

## `references.csv`

This document provides references for the `refs` column of the `tests.csv`.
The `refs` column contains ARIA roles, properties and states values associated with the test associated with the row in `test.csv`.  

### refId

The name of reference information. The following is a list of `refId`s that are often included:
* `author`
* `authorEmail`
* `designPattern` - The value contains the link to the design pattern found in ARIA Practices, like https://w3c.github.io/aria-practices/#checkbox
* `example` - **required** - The value contains the link to original example html from aria practices, like `https://w3c.github.io/aria-practices/examples/accordion/accordion.html`
* `reference` - **required** - The value contains a link to the reference `html` file for the example the user will be using doing the test, like `reference/2020-11-23_175030/checkbox-1/checkbox-1.html`. A skeleton for this reference can be generated from the `example` using the `update-reference` script. The reference should be placed in the `reference` directory for the test in a subdirectory named with the date of creation format `YYYY-MM-DD_HHmmss`. Anything this reference needs to change in a way that might effect test results (i.e not just fixing a typo) a whole new reference subdirectory should be created and this file should be updated.
* states, properties, roles - The key should be names of relevant roles, properties, and states for the example used in the `tests.csv`. The corresponding value should be the url with more information about this reference. 

### value

The value for the corresponding `refId`. 

## `tests.csv`

### `testId`

The test id.

### `title`

The title of the test is the name of the test. It should describe the interaction and the AT behavior in straightforward and brief terms. When reviewing support for the widget, a web author should be able to see whether a test with this name passes or fails and be able to get a reasonable idea of the experience of an AT user of this widget.

### `appliesTo`

The name of one or more assistive technologies, that is listed in `tests/support.json`, e.g. "NVDA,JAWS", or a group, e.g. "Desktop Screen Readers".

### `mode`

Same as in `commands.csv` documented above.

### `task`

Same as in `commands.csv` documented above.

### `setupScript`

Is a file name to a file in the `js` directory.  
For example, the file name "focusonfirstlink" corresponds to `js\focusonfirstlink.js`.

### `setupScriptDescription`

A short description on what the setup script does.

Examples:
* "sets focus on the 'Font' menu item"
* "sets focus on a link just before the menubar"


### `refs`

Space separated list of ARIA roles, properties and states associated with the test associated with the row.

### `instructions`

A short description of the task, starting with a verb.
If the description requires more than one statement, the `|` can be used to separate statements. 

Examples:
* "Navigate to the 'Text Formatting' menubar"
* "Open "Font" menu with down arrow. | Navigate to 'Sans-serif' menu item radio."

### `assertion1` through `assertion6`

The assertions are human-readable strings. The assertions fully describe the expected behavior of the assistive technology. The list contains the answer to the question "What information should be communicated to the users by the assistive technology as a result of this interaction?" in the preceding section.

Break the assertions down into a list of atomic observable. This is the list of required information a screen reader should communicate in order for the test to pass, and each assertion should be able to fail or pass independently of the others. The assertions should be written in terms of the example widget in order to leave no room for ambiguity as to what the tester should observe after performing the relevant key command. If a user should hear the accessible name when navigating to a checkbox, and the accessible name of the checkbox is "Lettuce", then the test author should write the assertion: "Name 'Lettuce' is conveyed".

The assertions can have priorities, the default is "1", but a assertion that is not as important can be given the priority "2".
To give an assertion the priority "2", start the string with `2:`.

Example assertions:
* "The role 'menubar' is conveyed"
* "The menubar name 'Text Formatting' is conveyed"
* "The menu item name "Font" is conveyed"
* "Availability of a submenu is conveyed"
* "2: The position of the item and number of items in the menubar are conveyed"

## Outdated documentation (TODO)

### A link tag that references an APG design pattern

There should be one link tag with href set to the APG example under test. For example, if you are writing tests of the two-state checkbox example, you should include the following link:

```
<link rel="help" href="https://w3c.github.io/aria-practices/examples/checkbox/checkbox-1/checkbox-1.html">
```

### Multiple link tags that reference the ARIA specification

There should be a link tag for the ARIA specification's definition of all the relevant roles and attributes that come into play during this test.

If you are writing a test for reading a checkbox, you should see the following tags:
```
<link rel="help" href="https://w3c.github.io/aria/#checkbox">
<link rel="help" href="https://w3c.github.io/aria/#aria-checked">
```

### A script element

The script will contain one test written according to the `aria-at-harness` test API. `verifyATBehavior` accepts an object with the following keys. These fully describe how to verify a behavior.

#### `setupTestPage`

This key is not mandatory. It is only necessary if the widget must be programmatically put into a state before the user should perform the single AT command. The "setupTestPage" value is a function that takes a document object after page load that represents the test page. The function should put the widget into the appropriate state to perform the test. For example, it might open a submenu or check a checkbox.

#### `specific_user_instructions`

The `specific_user_instructions` value is also a human-readable string. This value should be different for every test file. This string describes the action such that a tester can perform it without ambiguity, and to do so it is specific to the example widget (unlike the `task` above). For example, "navigate to the first checkbox" or "navigate through the first group in the second submenu".
