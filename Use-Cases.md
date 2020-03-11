# Aria-AT Use Cases
A Use Case is defined as a written description of a series of tasks performed by a user. It begins with the user’s goal and ends with said goal being met. It outlines, from the user’s perspective, how the system should respond or react to certain requests and interactions. 

The benefit of use cases is the added value of identifying how an application should behave and what could go wrong. They also provide a better understanding of the users’ goals, helping define the complexity of the application and the advantage of a better identification of requirement.

This document is the result of a series of conversations conducted with ARIA-AT contributors and stakeholders. It will serve as the foundation for defining the requirements and user interface for the project.

## Aria AT Test Runner use cases

### Creating a test run suite (Use Case 1)
| Use Case 1  | Test admin creates test run suite for a test plan |
| :--- | :--- |
| Actor  | Test admin  |
| Use Case Overview  | After test plans have been designed, reviewed and added to the system, the test admin creates a test run suite for each test plan. A suite consists of a run of the test plan for each AT/Browser combination. The test admin also prioritizes test run suites. After testers execute the runs, the Admin manages the review and publication process for each test run report.  |
| Trigger  | A test developer has designed new tests and test plans that have been reviewed, approved by the AT developers and added to the system.  |
| Precondition  | Test plans and tests went through a review process.  |

| Basic flow | Create a test run suite |
| :--- | :--- |
| Description | This is the main success scenario. It describes the situation where only creating a test run suite and adding it to the testers queue is required. |
| 1 | Test admin creates a test run suite by selecting the set of test runs covering a test plan |
| 2 | Test admin submits test run suite to the testers queue |

| Alternative Flow 1A  | Test admin needs to specify an assistive technology version |
| :--- | :--- |
| Description | This scenario describes the situation where test admin needs to specify an assistive technology version to be tested with |
| 1A1 | Test admin creates a test run suite by selecting the set of test runs covering a test plan |
| 1A2 | Test Admin selects a browser, an assistive tehcnology and a specific version for the test run|
| 1A3 | Test admin submits test run suite to the testers queue |

| Alternative Flow 1B  | Test admin assigns a test run a to specific group of testers |
| :--- | :--- |
| Description | This scenario describes the situation where a test admin needs to select, for whatever reason, a specific group of testers to execute a test run |
| 1B1 | Test admin creates a test run suite by selecting the set of test runs covering a test plan |
| 1B2 | Test admin selects a group of testeres based on the needs required to execute the test run |
| 1B3 | Test admin submits test run suite to the selected testers queue |

### Executing a test run (Use Case 2)
| Use Case 2  | Tester executes test run |
| :--- | :--- |
| Actor | Tester |
| Use Case Overview | Once a test run has been added to the tester's queue, the tester can execute it. |
| Trigger | The test admin has added a test run to the queue. |
| Precondition 1 | Test runs have been prioritized. |
| Precondition 2 | Test runs have been added to the tester's queue. |

| Basic flow  | Execute test run |
| :--- | :--- |
| Description | This is the main success scenario. It describes the situation where only executing and submitting the tests in a test run is required. |
| 1 | Tester selects a test run from the queue. |
| 3 | Tester verifies that the version of the assistive technology being used exactly matches the version required and that it is running with a default configuration as specified on the "Test setup requirements" page of the wiki. |
| 4 | Tester is presented with the first incomplete test in the sequence of tests in the test run. |
| 5 | Tester reads the instructions. |
| 6 | Tester follows the steps to execute the test. |
| 7 | Tester reviews the results of the test. |
| 8 | Tester goes to the next test in the tes run. |
| 9 | Tester submits the test run results once all tests are complete. |

| Alternative Flow 5A  | Instructions are not clear to tester |
| :--- | :--- |
| Description | This scenario describes the situation where a tester doesn’t understand the test instructions. |
| 5A1 | Tester reads test instructions. |
| 5A2 | Tester is confused about the test instructions. |
| 5A3 | Tester clicks a button that takes them to Github where they can create an issue from a template |

| Alternative Flow 6A  | Tester doesn’t have enough time to finish  |
| :--- | :--- |
| Description | This scenario describes the situation where the tester, for whatever reason, doesn’t have enough time to finish executing a test run. |
| 6A1 | Tester follows the steps to execute the test |
| 6A2 | Tester needs to make a pause for whatever reason |
| 6A3 | Tester saves their work in progress and closes the applicartion |

| Alternative Flow 6B  | Tester returns to the application to finish the execution of a test |
| :--- | :--- |
| Description | This scenario describes the situation where the tester has returned to the application to finish the execution of a test run that is in progress. |
| 6B1 | Tester opens a test run that has been partially executed. |
| 6B2 | Tester is presented with the first incomplete test in the sequence of tests in the test run. |
| 6B3 | Tester submits the test run results once all tests are complete. |

### Publishing test run results (Use Case 3)
| Use case 3  | Test admin publishes test run results |
| :--- | :--- |
| Actor | Test admin |
| Use Case Overview | Once at least two testers have executed a given test run, the results of this one goes to a draft mode where the test admin reviews them and later publishes them. |
| Trigger | At least two testers have executed a given test run and its results are ready to be reviewed. |
| Precondition 1 | At least two testers have executed the test run. |
| Precondition 2 | The test results are in draft mode. |

| Basic flow  | Publish test run results |
| :--- | :--- |
| Description | This is the main success scenario. It describes the situation where only minimal review and publishing the results of a test run is required. |
| 1 | Test admin reviews and compares the results of a test that was executed. |
| 2 | Test admin chooses the correct results. |
| 3 | Test admin publishes the results. |

| Alternative flow 1A  | Test results are wrong |
| :--- | :--- |
| Description | This scenario describes the situation where the results of the execution of a test are incorrect and need to be executed again. |
| 1A1 | Test admin reviews the results of a test that was execute. |
| 1A2 | Test admin finds out that the results are incorrect. |
| 1A3 | Test admin removes test results from draft mode. |
| 1A4 | Test admin adds test to the pipeline to be executed again. |





