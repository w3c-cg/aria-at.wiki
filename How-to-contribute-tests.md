Please provide questions/feedback for these instructions in [issue 18](https://github.com/w3c/aria-at/issues/18).

# What kinds of tests are we writing?

The ARIA-AT test suite aims to give web authors the ability to confidently create fully accessible websites by summarizing which ARIA attributes and roles are supported across all assistive technologies. To meet this goal, test authors must keep in mind both assistive technology users, as it is their experience we are aiming to summarize, and web authors, as web authors will be consuming the results of these tests and adjusting their code accordingly. The tests will also be written against the ARIA Practices Guideline's [example widgets](https://w3c.github.io/aria-practices/examples/index.html) in order to be able to display relevant support information side-by-side with best-practice examples of interactive web widgets.

Each ARIA-AT test describes a realistic interaction that a user might perform on an example widget. As a result, these tests do not test a single attribute or role in isolation, but instead a test a common combination of attributes and roles.

ARIA-AT tests must be generic. Tests are written in terms that can be used to describe the interaction of a user who uses any screen reader technology. For this iteration of the project, we are writing tests specifically for the screen readers Jaws, NVDA and VoiceOver. In the future, we intend to further generalize these test to apply to other assistive technologies.

# How to contribute tests

If you are writing tests for a new or untested example widget, you should first write a "test plan". A test plan is a comprehensive list of tests that should be written. For this test suite, a test plan is a list of all realistic interactions a user might have with the example widget. After you have this list, you can write tests for each interaction in the appropriate format.

## Step one: outline all interactions to test in a test plan

When writing the test plan, answer the following questions:

### 1. What are the ways user will interact with this widget?

A widget can be comprised of one or more interactive parts (such as a menubar full of menuitems that control submenus with more menuitems). For each part of the widget, list all possible interactions. There are categories of interactions that apply to all widgets, such as:

a. User navigates to the widget (or a part of the widget)
b. User changes the state of the widget (or a part of the widget)
c. User navigates through a set of items or past the boundary of a group of items.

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

## Step two: Encode each interaction into a test.

Tests are mostly declarative. They describe the actions a user should take and the ideal behavior of the screen reader in response to the action. Accordingly, the test is broken down into separate observable "behaviors". A test can verify one or more behavior.

For each interaction you listed in the previous step, you should create a test file. You can copy the template file under `tests/resources/TEMPLATE_TEST_FILE.html`. The test file you create should be placed in a directory that is named after the APG design pattern that includes the example you are testing.

The test file is an HTML file with some metadata and a single script tag. All test files should include the following parts:

### Test name in the title tag

The title of the test is the name of the test. It should describe the interaction and the AT behavior in straightforward and brief terms. When reviewing support for the widget, a web author should be able to see whether a test with this name passes or fails and be able to get a reasonable idea of the experience of an AT user of this widget.

### A link tag that references an APG design pattern

There should be one link tag with href set to the design pattern in the APG that contains the example under test. For example, if you are writing tests of the two-state checkbox example, you should include the following link:

```
<link rel="help" href="https://www.w3.org/TR/wai-aria-practices-1.1/#checkbox">
```

### Multiple link tags that reference the ARIA specification

There should be a link tag for the ARIA specification's definition of all the relevant roles and attributes that come into play during this test.

If you are writing a test for reading a checkbox, you should see the following tags:
```
<link rel="help" href="https://w3c.github.io/aria/#checkbox">
<link rel="help" href="https://w3c.github.io/aria/#aria-checked">
```

### A script element

The script will contain one or more behavior tests written according to the `aria-at-harness` test API

The `aria-at-harness` test API has two mandatory functions:
- `verifyATBehavior` should be used to write declarative tests of a user actions and AT responses to that interaction.
- `displayTestPageAndInstructions` opens the test page (specifically, an APG example widget in it's own window) and display the declarative tests iteratively.

`verifyATBehavior` accepts an object with the following keys. These fully describe how to verify a behavior.

#### `setupTestPage`

This key is not mandatory. It is only necessary if the widget must be programmatically put into a state before the user should perform the single AT command. The "setupTestPage" value is a function that takes a document object after page load that represents the test page. The function should put the widget into the appropriate state to perform the test. For example, it might open a submenu or check a checkbox.

#### `modes`

The `modes` value is a list of one or more [screen reader modes](https://github.com/w3c/aria-at/wiki/Screen-Reader-Terminology-Translation#desktop-screen-reader-terms). If an interaction can be performed while the screen reader is in a given mode, you should include that mode in this list.

#### `task`

The `task` value is a human-readable string. The content of the string is a generic description of an action a user takes in the form of `<action> <noun>`, such as "operate checkbox" or "navigate to menuitem" or "navigate through checkbox group".

The `task` string is used as a key to find the set of specific AT commands a user should perform during the execution of the test. These are the sets of the commands that constitute the answer to the question "When will this information be communicated" described in step one of test writing above. It is possible that the same `task` string will used for more than one tests you write for a single widget (for example, if you are testing navigating to a menuitem in a menubar and navigating to a menuitem in a submenu, the task in both cases will be "navigate to menuitem"). In general, all tests that should be performed using the same set of commands should have the same `task` string.

#### `specific_user_instructions`

The `specific_user_instructions` value is also a human-readable string. This value should be different for every test file. This string describes the action such that a tester can perform it without ambiguity, and to do so it is specific to the example widget (unlike the `task` above). For example, "navigate to the first checkbox" or "navigate through the first group in the second submenu".

#### `assertions`

The `assertions` value is a list of human-readable strings. The assertions fully describe the expected behavior of the assistive technology. The list contains the answer to the question "What information should be communicated to the users by the assistive technology as a result of this interaction?" in step one of test writing above.

Break the assertions down into a list of atomic observables. This is the list of required information a screen reader should communicate in order for the test to pass, and each assertion should be able to fail or pass independently of the others. The assertions should be written in terms of the example widget in order to leave no room for ambiguity as to what the tester should observe after performing the relevant key command. If a user should hear the accessible name when navigating to a checkbox, and the accessible name of the checkbox is "Lettuce", then the test author should write the assertion: "The name 'Lettuce' is announced".

### When should you verify multiple behaviors in a single test file?

In some scenarios, there will be multiple behavior tests in a single file. This might happen when you want to perform the same interaction but under slightly different states for the widget. The goal is for there to be a single test of an interaction, and for a tester to be able to test that interaction under slightly different circumstances. For example, you should verify the behavior of an AT after a user navigates to an unchecked checkbox and  after a user navigates to an checked checkbox in the same test.
