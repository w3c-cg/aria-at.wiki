## About this page

This is a draft of a new version of the [[Working Mode]].
Please  use [issue 375](https://github.com/w3c/aria-at/issues/375) for feedback and discussion.

## Definitions

This is a test link to definition of [test](https://github.com/w3c/aria-at/wiki/Glossary#test).

And this is a test using different syntax for [[definition of assertion|Glossary#assertion]].


*   _Assertion_: Specifies an assistive technology behavior that is expected because a given accessibility semantic exists in a given context. For example, specifies how a screen reader is expected to behave when reading an element that has the checkbox role.
*   _Assertion priority_: Specifies whether an assertion is “must have” or “optional”.
*   _Expected user setting_: Specifies a non-default user setting in an AT for a test.
*   _Test_: Specifies assertions to test in a specific scenario, where each assertion has a priority and optionally an expected user setting. That is, given an implementation of an ARIA design pattern, specifies a task for a tester to complete and the assertions that need to be tested after completing the task. For example, given a checkbox, read the checkbox and then test that it's role, name, and state are correctly conveyed. Note that a screen reader may provide multiple commands that read a checkbox. So, a test includes a list of commands for the tester to test.
*   _Test plan_: Specifies all tests for a particular implementation of an ARIA design pattern. A plan covers all AT currently supported by the project, e.g., all tests for all AT for the grouped checkbox example.
*   _Test plan run_: A run of a test plan for a specific browser/AT combination, e.g., run the checkbox test with JAWS and Chrome.
*   _Test plan run suite_: The set of test plan runs that covers all applicable, in-scope AT/Browser combinations for a test plan. In the present scope, we have 6 AT/Browser combinations, so a test plan run suite would have 6 test plan runs and cover a given test plan.
*   _Test cycle_: A collection of test plan run suites completed using a defined set of specific assistive technology versions. Thus, the testers would not choose which version of JAWS to use for the JAWS runs. The runs would specifically require a version, such as JAWS 2020.1912.11. A full test cycle would be a round of testing that completes all test plans using all in-scope assistive technologies at specific versions.
*   _Full test cycle_: A test cycle including all available test plan run suites.
*   _Partial test cycle_: An arbitrary subset of full test cycle. This could be used for re-running a specific test plan or a specific browser/AT combination.
*   _Raw test results_: Results from a tester running a test.
*   _Draft test results_: Consolidated test results based on the raw test results.
*   _Reviewed test results_: Draft test results that have been marked as reviewed by one or more AT developers.

## Roles

Role | Responsibility
-----|---------------
Test developer | Research AT behavior, propose assertions, and develop test plans and tests.
Test admin | Manage tests, support testers to understand instructions, review test results, resolve differences in raw test results, and publish draft test results.
Tester | Manually run tests.
AT developer | Review assertions, assertion priorities, draft test results, and fix bugs in AT.
Web developer (or other interested party) | Review assertions, assertion priorities, and draft test results.
Community Group | Develop consensus on assertions and assertion priorities.
Community Group Chair | Resolve conflicts
ARIA Working Group | Follow up on issues with the ARIA specification, browser implementations, or OS-level accessibility API implementations.
APG Task Force | Follow up on issues with the WAI-ARIA Authoring Practices document.

## Process

1. (Test developer) Select a GitHub issue specifying an ARIA design pattern implementation for which a test plan is needed from the “[Test Plan Workflow](https://github.com/w3c/aria-at/projects/1)” GitHub project’s backlog. All documentation of the test plan development will be recorded in the GitHub issue.
2. (Test developer) Read the relevant parts of the [ARIA specification](https://w3c.github.io/aria/) and the [APG](https://w3c.github.io/aria-practices/) to understand the intent of the accessibility semantics and features present in the implementation that will be tested. Document understanding and provide links in the GitHub issue.
3. (Test developer) If there are native OS components with similar accessibility semantics, study how AT behaves when using those components. Document relevant findings in the GitHub issue.
4. (Test developer) Research any special AT configuration requirements. If some relevant accessibility semantics are not supported using the default AT configuration, explore and document the AT configuration changes needed to convey the semantics. Document relevant findings in the GitHub issue.
5. (Test developer) [Write a test plan](https://github.com/w3c/aria-at/wiki/How-to-contribute-tests) that proposes assertions, assertion priorities, and expected user settings, that:
    *   Are aligned with the intent of the ARIA specification and APG documentation.
    *   Are aligned with what ATs already do or what the test developer believes the AT developers are willing to implement.
6. (Community Group) Internal review of the proposed assertions, assertion priorities, and expected user settings.
7. (AT developer, optionally Web developer) Review the proposed assertions, assertion priorities, and expected user settings (within 3 weeks prior to next full test cycle)
8. (Test developer) Address any review feedback.
9. (Test admin) Initiate a full test cycle or a partial test cycle. Assign testers to different test plan runs.
10. (Tester) Run the test as part of a test cycle. Each test is run by two testers.
11. (Tester) Report raw test results.
12. (Tester, Test admin) Resolve any differences between raw results from different testers.
13. (Test admin) Report draft test results.
14. (AT developer, optionally Web developer) Review the draft test results. (Timebox: TODO)
    *   Provide feedback if any in the relevant GitHub issue.
    *   (Test admin) Mark test results as reviewed if they are OK.
    *   AT developers may change their implementation and ask the Community Group to re-run the test in a new build/version.
15. (Community Group) Address any feedback on the draft test results. This can include changing test plans, tests, and re-running tests.
16. (Community Group) Report reviewed test results.
17. (Community Group) If there are issues in the ARIA specification, the APG document, browser implementations, or OS-level accessibility API implementations, then file an issue for the ARIA Working Group or APG Task Force as appropriate.
18. (AT developer) If there is a bug in AT, file the bug for the AT.
19. (AT developer) Fix the bug, or provide (late) feedback on the test.

The chairs should seek wide review at a regular cadence.

## Conflict resolution

If agreement regarding (1) what is being asserted in a test or (2) the assertion’s priority, or (3) the assertion’s expected user setting cannot be reached, it can be resolved as follows:

*   The test author should evaluate the feedback and make a decision on whether to redo steps 5-13, or respond and keep the test as-is.
*   If the involved AT developers agree with each other but disagree with the test author, then:
    *   The test author should edit the test plan and the test to reflect AT developer consensus, or escalate to the chairs.

In any case, if agreement still cannot be made, either party can escalate to the chairs.

## Escalation to chairs

Escalate by sending an email to the Chairs, or at-mentioning the Chairs in the relevant GitHub issue.

The Chairs attempt to resolve the conflict. If this is not possible, the Chairs can opt for one of the following, as they deem appropriate:

*   Find a solution that is mutually acceptable.
*   Choose one behavior based on merit or based on majority implemented behavior in AT.
*   Raise the issue with the ARIA WG.
*   Remove the test.

The chairs should respond within TODO.

## Test Runner

The [development plan of the test runner](https://docs.google.com/document/d/1nm4bIZf-lUnSon6LeUMxor1fjXk9TsZdcsxmCTOyIFM/edit) is outlined in a separate document.

Provide feedback by reporting an issue in GitHub with “[test-runner]” prefix in the issue summary.

If there are disagreements that can’t be resolved among the involved parties, the issue can be escalated to the chairs.

## GitHub management

Anyone in the community group can and is encouraged to review PRs.

@mfairchild365 and @zcorpan are able to merge reviewed PRs to protected branches.

These labels exist for issues and PRs:

*   `test`
*   `process`
*   `documentation`
*   `test-runner`
*   `test-report`
*   `feedback`
*   `prototype-test-runner`
*   `revisit later`
*   `Agenda+` for adding something to the teleconference agenda
*   `Agenda+` F2F for adding something to the next face-to-face meeting agenda
*   `AT: <product>` for different AT products

The workflow for test plans is managed in [this project board](https://github.com/w3c/aria-at/projects/1), where the “steps” in the columns refer to the process defined in this document for tests.