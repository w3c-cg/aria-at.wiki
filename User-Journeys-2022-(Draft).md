# Introduction

This page outlines user journeys in the [ARIA-AT App](https://aria-at.w3.org/) for the following user personas:
- [Test Admin](#user-persona-test-admin)
- [AT Developer](#user-persona-at-developer)

The specific scenarios and use cases are derived from the [working mode](https://github.com/w3c/aria-at/wiki/Working-Mode). These user journeys will be used to prioritize the design and development of new features, user interfaces, and user flows for ARIA-AT App in 2022.

**Status: DRAFT**

# User Persona: Test Admin 

## Phase 1: Test Plan Research and Development

### Scenario 1: Add draft test plan to Test Queue

* **Use Case Overview:** When a Test Developer indicates a Test Plan is ready for community review, the Admin will then make it available through the Test Queue in the app.
* **Trigger:** The Admin has been notified that a new Test Plan is ready for review and has been merged into the main branch.
* **Precondition:** The Test Plan has been merged into main.
* **User Journey:**
  1. Navigates to the Test Queue.
  2. Opens "Add Test Plans to the Test Queue" disclosure.
  3. Selects a Test plan from the Test Plan dropdown.
  4. Selects a Test plan version from the Test Plan Version dropdown.
  5. Selects an Assistive Technology from the dropdown.
  6. Selects a Browser from the dropdown.
  7. Clicks "Add Test Plan to Test Queue" button.

## Phase 2: Draft Test Plan Review

### Scenario 2: Review Test Plan Conflicts where the root cause is tester interpretation

* **Use Case Overview:** When at least two testers have fully executed a Test Plan in at least one browser and results from the different testers conflict with one another due to tester interpretation.
* **Trigger:** The Admin has been notified (or noticed themself) that a Test Plan has been fully executed by at least two testers and there are conflicts.
* **Precondition:** A Test Plan run is fully executed by at least two testers and the "Conflicts" label is displayed for the Test Plan in the Test Queue.
* **User Journey:**
  1. Navigates to the Test Queue.
  2. Identifies the Test Plan with conflicts.
  3. Clicks the "Opens run as" button.
  4. Selects a Tester from the "Open run as dropdown" who has completed the Test Run.
  5. Lands in the Test Run Page.
  6. Navigates through the Test Navigator Nav to identify tests with conflicts.
  7. Clicks a Test with conflicts in the Test Navigator Nav.
  8. Clicks the "Review Conflicts" button in the Alert displayed above the Test.
  9. Reviews conflicts details displayed in the modal.
  10. Facilitates conversation with testers to identify which result should be modified.
  11. Click the "Edit Results" button underneath the Test.
  12. Modifies the test results.
  13. Clicks the "Submit Results" or the "Next Test" button.

### Scenario 3: Review Test Plan Conflicts where the root cause is an error in the test

* **Use Case Overview:** When at least two testers have fully executed a Test Plan in at least one browser and results from the different testers conflict with one another due to an error in the test.
* **Trigger:** The Admin has been notified (or noticed themself) that a Test Plan has been fully executed by at least two testers and there are conflicts.
* **Precondition:** A Test Plan run is fully executed by at least two testers and the "Conflicts" label is displayed for the Test Plan in the Test Queue.
* **User Journey:**
  1. Navigates to the Test Queue.
  2. Identifies the Test Plan with conflicts.
  3. Clicks the "Opens run as" button.
  4. Selects a Tester from the "Open run as dropdown" who has completed the Test Run.
  5. Lands in the Test Run Page.
  6. Navigates through the Test Navigator Nav to identify tests with conflicts.
  7. Clicks a Test with conflicts in the Test Navigator Nav.
  8. Clicks the "Review Conflicts" button in the Alert displayed above the Test.
  9. Reviews conflicts details displayed in the modal.
  10. Clicks the "Raise an Issue for Conflict" to create a Github Issue.
  11. Facilitates Community Group conversation about the failure.

## Phase 3: Candidate Test Plan Review

### Scenario 4: Promote a Draft Test Plan to Candidate Test Plan

* **Use Case Overview:** When at least two testers have fully executed a Test Plan in at least one browser and all review issues are close.
* **Trigger:** The Admin has been notified (or noticed themself) that a Test Plan has no conflicts anymore.
* **Precondition:** All review issues are close and at least two testers have generated equivalent test results in at least one browser.
* **User Journey:**
  1. Navigates to the Test Queue
  2. Identifies Test Plan that went through the review.
  3. Clicks the "Mark as Candidate" button. (Note: This  is currently labeled as "Mark as in Review")

## Phase 4: Recommended Test Plan Reporting

### Scenario 5: Promote a Candidate Test Plan to Recommended Test Plan

* **Use Case Overview:** When a test plan has been in the Candidate phase for at least 120 days and there are no open test plan issues.
* **Trigger:** The Admin has been notified (or noticed themself) that a Test Plan has been in the Candidate phase for at least 120 days. 
* **Precondition:** The test plan has been in the Candidate phase for at least 120 days and no issues have been open for it.
* **User Journey:**
  1. Navigates to the Test Queue.
  2. Clicks the "Mark as Recommended" button. (Note: This  is currently labeled as "Mark as Finalized".)

### Scenario 6: Publish a Recommended Test Plan Report

* **Use Case Overview:** When a test plan has been promoted to Recommended it is ready to be published.
* **Trigger:** An AT Developer has promoteda Candidate Test Plan to Recommended. (Note: This action doesn't exist in the app yet.)
* **Precondition:** A Candidate Test Plan has been promoted to Recommended.
* **User Journey:**
  1. Navigates to the Test Queue.
  2. Identifies Recommended Test Plan.
  3. Clicks the "Publish Report" button. (Note: This action doesn't exist in the app yet but it would be nice to have a button that explicitly publishes a report.)

### Scenario 7: Add a new AT Version to the app 

* **Use Case Overview:** When a new version of an in-scope AT is released, the Test Admin needs to make it available for testers.
* **Trigger:** A new version of an AT has been released.
* **Precondition:** None.
* **User Journey:**
  1. Navigates to the Test Queue.
  2. Opens "Manage Assistive Technology Versions" disclosure.
  3. Selects an AT from the dropdown.
  4. Clicks the "Add a New Version" link.
  5. Paste the version number in the input field.
  6. Clicks the "Add Version" button.

# User Persona: AT Developer

## Phase 3: Candidate Test Plan Review

### Scenario 1: Review a Candidate Test Plan with no failing assertions

* **Use Case Overview:** When a Test Plan has been promoted to the Candidate and it is ready to be reviewed by AT Developers.
* **Trigger:** The AT Developer has been notified that a Test Plan is ready to be reviewed
* **Precondition:** The Test Plan needs to be promoted to Candidate.
* **User Journey:**
  1. Navigates to the Test Reports page.
  2. Identifies the Candidate Test Plan to review. (Note: There's currently no way to differentiate a Candidate Test Plan from a Recommended one from the Reports Page. It would be good to have some sort of label for them. Candidate Test Plans should only be available to Admins and AT Developers, maybe even Testers?, while Recommended Test Plans should be public, meaning the user doesn't need to log in to see them.)
  3. Clicks the Candidate Test Plan name.
  4. Scrolls through the Report to identify the AT/Browser combination to review.
  5. Goes through the tests in the Reports Table to review the passing and failing assertions.
  6. Clicks on one of the Test Names.
  7. Scrolls through the table to see if there are any failures. (Note: There are a few different actions and paths an AT Developer could take from here.)
    - Opens the Test to review it.
    - Opens the Test Run for the Test Plan they are reviewing. (Note: This option is not implemented in the app yet, but it would be nice for an AT Developer to see the Test Run for a Test Plan. This of course without being able to make any edits.)
  8. Navigates back to the main Test Plan report's page and clicks the "Test Plan reviewed". (Note: This is something that's not implemented but an idea to discuss. I think it would be good for the AT Developer to mark a Test Plan as "reviewed with no issues" or something like that. Something that could tell the Admins: "ok this one's good to go now and it's ready to be promote it to Recommended when the Admin's ready".)

### Scenario 2: Raise an Issue for a Candidate Test Plan with failing assertions

* **Use Case Overview:** When an AT Developer reviews failing assertions of a Candidate Test Plan and creates issues for them.
* **Trigger:** The AT Developer has been notified that a Test Plan is ready to be reviewed.
* **Precondition:** A Candidate Test Plan has failing assertions.
* **User Journey:**
  1. Navigates to the Test Reports page.
  2. Identifies the Candidate Test Plan to review.
  3. Clicks the Candidate Test Plan name.
  4. Scrolls through the Report to identify the AT/Browser combination to review.
  5. Goes through the tests in the Reports Table to review the passing and failing assertions.
  6. Clicks on one of the Test Names.
  7. Scrolls through the table to identify failing assertions.
  8. Clicks the "File and Issue" button in one of the failing assertions. (Note: This is something that's not implemented but an idea to discuss.It would be nice for the AT Developer to create an issue referencing an specific assertion within a test.)

### Scenario 3: Review a Candidate Test Plan after issues have been resolved

* **Use Case Overview:** When a Test Plan's failing assertions have been resolved and it's ready to be reviewed again by the AT Developer.
* **Trigger:** The AT Developer has been notified that a Test Plan's issues have been resolved and it's ready to be reviewed again.
* **Precondition:** The Test Plan "Issue indicator" is not present or displays "0 remaining" (Note: This is something that's not implemented but an idea to discuss. When an AT Developer creates an issue for a specific assertion, it would be nice to have an indicator at a high level that displays how many open issues there are for a given Test Plan. These could be automatically updated when they are closed on Github)
* **User Journey:**
  1. Navigates to the Test Reports page.
  2. Identifies the Candidate Test Plan to review.
  3. Clicks the Candidate Test Plan name.
  4. Scrolls through the Report to identify the AT/Browser combination to review.
  5. Notices there are 0 issues remaining
  6. Goes through the tests in the Reports Table to review the passing and failing assertions again.
  7. Clicks on one of the Test Names.
  8. Scrolls through the table.
  9. Navigates back to the main Test Plan report's page and clicks the "Test Plan reviewed".