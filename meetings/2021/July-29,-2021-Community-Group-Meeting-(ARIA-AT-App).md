## Agenda for July 29, 2021 Community Group Meeting (ARIA-AT App)
### Preamble

* Meeting focus: ARIA-AT App development update and next sprint plan
* Next ARIA-AT App meeting: August 12
* Quick announcements:
    * Note: This meeting wiki page is for the ARIA-AT App workstream. There will be separate pages for the Test Writing / workstream meetings and combined CG meetings.

### Proposed Agenda Items

1. Current Sprint
    * Test Run: Connect frontend to new API
    * Test Run: Results validation
    * Test Renderer: Merged, no user facing change yet
    * Test Queue: Deployment and bugfixes
1. Upcoming Sprint
    * Test Run: Integrate Test Renderer to remove iFrame
    * Settings Page
1. Coordination with Test Review / Onboarding
    * If we deploy around the middle of August, the CG will use the interim time to coordinate a process for test reviewing, solicit volunteers, and document instructions
1. Sharing Test Queue sandbox
    * Wiki page link with instructions: https://github.com/w3c/aria-at-app/wiki/Sandbox-Environment
    * New Features:
        * "Add a Test Plan to the Queue" button at the top of the Test Queue that opens a modal
        * "Remove" button under the "Actions" column for each Test Report in the Test Queue
    * Caveats
        * No other pages are hooked up yet, so the Test Run page will not work yet and the other pages in the navbar will not load.
        * The version select in the new Test Plan modal shows git hashes for now, but will show human-readable versions pending consensus on format
        * Some test plan names are slugified placeholders for now, pending an issue with the aria-at repo supports.json file