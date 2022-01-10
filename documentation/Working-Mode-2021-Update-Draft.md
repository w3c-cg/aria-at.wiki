## About this page

This is a draft of a new version of the [[Working Mode]].
Please  use [issue 375](https://github.com/w3c/aria-at/issues/375) for feedback and discussion.

## Roles

Role | Responsibility
-----|---------------
Test developer | Research assistive technology behavior, propose [assertions](Glossary#assertion), propose tests, and formulate [draft test plans](Glossary#draft-test-plan).
ARIA-AT Community Group | Review draft test plans to develop consensus on tests, assertions, and assertion priorities, moving draft test plans to [candidate status](Glossary#candidate-test-plan).
Tester | Manually run tests to produce report data.
AT developer | Review candidate test plans, raise test plan issues, review assertion failures, utilize failure data to resolve AT bugs.
ARIA-AT Community Group Chair | Manage  working mode process and resolve conflicts.
Test admin | Manage reporting database access,  support test plan review process.
APG Task Force | Resolve issues in test cases based on examples in the WAI-ARIA Authoring Practices Guide.
ARIA Working Group | Follow up on issues with the ARIA specification, browser implementations, or OS-level accessibility API implementations.
Web developer (or other interested party) | Utilize report data to identify  root causes of unexpected AT behaviors in their products. If discrepancies with ARIA-AT reports arise, raise issues.

## Process

### Summary

The   working mode process describes how the ARIA-AT community group works with stakeholders to define expectations for assistive technologies.
The ultimate goal of the process is to achieve stakeholder consensus for  expectations so assistive technologies that meet the expectations are interoperable.
The project's primary deliverables are interoperability reports about which expectations are met by each assistive technology.

The expectations are defined in [[test plans|Glossary#test-plan]].
The following sections describe the steps the community group follows to develop and report on expectations for each test plan.
In practice, at any given time, there are multiple test plans moving through the process that could all be at different steps; many test plans are  developed and executed in parallel.

AT a high level, the process is broken into the following phases:
1. **Test research and development:** The scope of assistive technology expectations for a specific set of assistive technologies and a specific accessibility semantic or design pattern implementation is defined, relevant  existing behaviors are documented, and a set of tests for the in-scope assistive technologies is proposed in a draft test plan.
1. **Draft test review:** The community group vets the quality and potential efficacy of the plan by running the draft tests to generate  results for each in-scope assistive technology. When the community group believes  a draft plan is ready for review by assistive technology developers and other relevant stakeholders, the plan and   test results are published in a  candidate test plan report.
1. **Candidate test phase:** Developers of the in-scope assistive technologies have 120 days to begin providing feedback on candidate test plan reports. After 180 days in the candidate phase, as long as all feedback from  assistive technology developers has been resolved, the candidate test plan and its report are promoted to the recommended test plan status.
1. **Recommended test phase:** Recommended test plans are repeatedly  executed as in-scope assistive technology and browser versions change. Regressions and any unexpected behaviors flag the report for the failing assistive technology as requiring issue triage. Anyone who reads a report and believes they have discovered an error may also raise an issue, which will also flag the report as requiring issue triage.
1. **Recommended report issue triage:** The community group has 30 days to identify a resolution plan for each issue raised   against a recommended test plan report. Resolution plans for valid issues that require changes to assertions or commands may return the test plan to either the draft or candidate phases, depending on the severity and scope of the issue. Corrections that do not alter assertions or commands can be made  without changing the status of the test plan. All changes are publicly logged.


### Test Research and Development Phase

1. (Community Group) Populate the backlog in the [Test Plan Workflow Github Project](https://github.com/w3c/aria-at/projects/1)
   with GitHub issues specifying [[test cases|Glossary#test-case]]   for which a [[test plan|Glossary#test-plan]] is needed. 
   The community group is responsible for setting the current scope of the backlog, such that it covers the accessibility semantics and assistive technologies being prioritized by the community group.
1. (Test developer) Select a GitHub issue specifying a test case for which a test plan is needed from the backlog in the [Test Plan Workflow Github Project](https://github.com/w3c/aria-at/projects/1).
   All documentation of the test plan development will be recorded in the GitHub issue for that test case.
1. (Test developer) Read the relevant parts of the [ARIA specification](https://w3c.github.io/aria/) and the [APG](https://w3c.github.io/aria-practices/) to understand the intent of the accessibility semantics and features present in the test case. Document understanding and provide links in the GitHub issue.
1. (Test developer) If there are native OS components with similar accessibility semantics, study how AT behaves when using those components. Document relevant findings in the GitHub issue.
1. (Test developer) Research any special AT configuration requirements. If some relevant accessibility semantics are not supported using the default AT configuration, explore and document the AT configuration changes needed to convey the semantics. Document relevant findings in the GitHub issue.
1. (Test developer) Create a draft pull request in the aria-at repo containing a [draft test plan](How-to-contribute-tests)  proposing instructions, commands, assertions, assertion priorities, and expected user settings that:
   *   Are aligned with the intent of the ARIA specification and APG documentation.
   *   Are aligned with what ATs already do or what the test developer believes the AT developers are willing to implement.
1. (Test admin) When a test developer indicates a draft test plan is ready for community group review, merge the pull request into the main branch of the aria-at repo, and create a draft test plan in the [ARIA-AT Test Queue](https://aria-at.w3.org/test-queue).

### Draft Test Review


1. (Community Group) Review and run the tests in the draft test plan and raise issues if the plan is incomplete, inaccurate, overly restrictive, excessively  prescriptive, does not satisfy editorial conventions, contains scripting bugs, or otherwise does not meet community group standards for test plans.
1. (test developer) Resolve issues raised against draft test plan. If an issue is due to a problem with the ARIA specification, the APG, a browser, or an OS-level accessibility API, then:
   * File an issue for the ARIA Working Group or APG Task Force as appropriate.
   * Raise an issue in the aria-at repo for each [[blocked accessibility semantic|Glossary#blocked-accessibility-semantic]]. Label the issue "blocked accessibility semantic".
   * In each blocked semantic issue, reference the appropriate specification and the issue raised against that specification.
   * Remove assertions effected by the blocked semantic.
   * Catalog each assertion that was removed in the test plan development issue and reference the appropriate blocked semantic issue.

### Candidate test phase


1. (Test admin) When all the following conditions are met, promote draft test plan to [[candidate test plan|Glossary#candidate-test-plan]]:
   * All review issues are closed.
   * [[Equivalent test run results|Glossary#equivalent-test-results]] have been generated by at least 2 testers in at least one browser.
1. (Test admin) Notify developers of the in-scope assistive technologies that  the candidate test report is available for their review and of the due date for initial feedback.
1. (AT developer) Within 120 days, if the plan is not satisfactory, raise issues in the aria-at repo.
1. (Test admin, Test developer, and AT developer) Collaborate to resolve test plan issues within 60 days. After the plan has been in the candidate phase for 180 days, if any issues remain open, do one or more of  the following:
   * Agree to extend candidate phase for a specific time period.
   * Agree the  [[assertion priority|Glossary#assertion-priority]] of a disputed assertion can be changed from required to optional.
   * Agree that a disputed assertion is unnecessary and remove it from the plan.
   * Agree that an [[accessibility semantic is blocked|Glossary#blocked-accessibility-semantic]] by an upstream issue, and assertions that test it should be removed.  
1. (test developer) If closing a test plan issue required agreement that an accessibility semantic is blocked by a problem with the ARIA specification, the APG, a browser, or an OS-level accessibility API, then:
   * File an issue for the ARIA Working Group or APG Task Force as appropriate.
   * Raise an issue in the aria-at repo for each [[blocked accessibility semantic|Glossary#blocked-accessibility-semantic]]. Label the issue "blocked accessibility semantic".
   * In each blocked semantic issue, reference the appropriate specification and the issue raised against that specification.
   * Remove assertions effected by the blocked semantic.
   * Catalog each assertion that was removed in the test plan development issue and reference the appropriate blocked semantic issue.

### Recommended test phase

1. (Test admin) Promote candidate test plan to [[recommended test plan|Glossary#recommended-test-plan]] when all the following conditions are met:
   * The test plan has been in candidate phase for at least 120 days.
   * There are no open test plan issues.
1. (Tester) For any test plan that does not have a published report for a current assistive  technology and browser combination, manually execute a [[test plan run|Glossary#test-plan-run]] for that combination.
1. (Test admin) When all the following conditions are met, publish report for a [[test plan run|Glossary#test-plan-run]]:
   * There are [[equivalent test results|Glossary#equivalent-test-results]] from at least one other tester using a [[comparable AT/Browser combination|Glossary#comparable-product-versions]].
   * If conflicting  results generated  from other testers or other versions of the same AT/Browser combination exist, root cause   of the conflicts is determined to be   either product version differences or tester error. If due to product versions, update the version comparability database.
1. (test developer) For every published test run report, update expected results database with expected output data from manual test runs for every command where all assertions are designated as supported. **Note:** Good expected outputs are utilized by automated tests and are not part of the test plan, so updating expected output  does not effect the test plan version.
1. (Test developer and AT developer) For all commands where test results indicate an assertion is either not supported or incorrectly supported:
   * Collaborate to define expected output and update database of expected outputs.
   * File an interoperability bug against the AT.
1. (Test developer) Configure automated testing for the test plan.
1. (AT developer) Resolve interoperability bugs; optionally integrate the aria-at test into build process.
1. (Test admin) When a new version of an AT or browser is released:
   * Update version tracking database
   * Configure automated tests to run with the new versions.

### Issue Triage for Recommended Test Plans

1. (Community Group) When automated tests indicate a potential  regression in support, do one of the following:
   * If root cause is  an acceptable change in AT output, update expected output database, update version comparability database, and re-run test.
   * If root cause is an AT bug, file an AT interoperability bug.
   * If root cause is a browser or an OS-level accessibility API bug, raise a bug with the owner of that product.
1. (Community Group) When an issue is raised questioning the accuracy of a test report:
   * Mark the report for that test as disputed.
   * Within 30 days, determine whether the report should be retracted and what corrective action, if any to take.
   * If the community group does not support the claims in the issue, document the rationale and remove the disputed status of the report.

## Conflict resolution

If agreement regarding (1) what is being asserted in a test or (2) the assertion’s priority, or (3) the assertion’s expected user setting cannot be reached, it can be resolved as follows:
*   The test developer should evaluate the feedback and make a decision on whether to modify the test or respond and keep the test as-is.
*   If the involved AT developers agree with each other but disagree with the test author, then:
   *   The test developer should edit the test plan and the test to reflect AT developer consensus, or escalate to the chairs.

In any case, if agreement still cannot be made, either party can escalate to the chairs.

## Escalation to chairs

Escalate by sending an email to the Chairs, or at-mentioning the Chairs in the relevant GitHub issue.

The Chairs attempt to resolve the conflict. If this is not possible, the Chairs can opt for one of the following, as they deem appropriate:
*   Find a solution that is mutually acceptable.
*   Choose one behavior based on merit or based on majority implemented behavior in AT.
*   Raise the issue with the ARIA WG.
*   Remove the test.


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