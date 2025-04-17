## Agenda for April 17, 2025 Community Group Meeting

### Review agenda and next meeting dates

* Requests for changes to agenda?
* Next Community Group Meeting: Wednesday April 23
* Next AT Driver Subgroup meeting: Monday May 12

### Current status

* Goal for June 30, 2025: TBD
* [Test plan update tracker in Google Sheets](https://docs.google.com/spreadsheets/d/14QIhQB9ufdUdZNhb3TNZzoZkGBq0oHawft-S5pm0ioY/edit?gid=0#gid=0)

#### 14 refactored plans in candidate review

Plan | Vispero | Apple
--- | --- | ---
[Action Menu Button Example Using aria-activedescendant](https://aria-at.w3.org/data-management/menu-button-actions-active-descendant) | In Review | In Review
[Action Menu Button Example Using element.focus](https://aria-at.w3.org/data-management/menu-button-actions) | Not Started | Not Started
[Alert](https://aria-at.w3.org/data-management/alert)| Approved | In Review
[Color Viewer Slider](https://aria-at.w3.org/data-management/horizontal-slider) | in review | Not started
[Command Button](https://aria-at.w3.org/data-management/command-button)| Approved | In review
[Disclosure Navigation Menu Example](https://aria-at.w3.org/data-management/disclosure-navigation) | In Review | Not Started
[Link Example 1 (span element with text content)](https://aria-at.w3.org/data-management/link-span-text)| Approved | In review
[Link Example 2 (img element with alt attribute)](https://aria-at.w3.org/data-management/link-img-alt) | In Review | Not started
[Link Example 3 (CSS :before content property on a span element)](https://aria-at.w3.org/data-management/link-css) | In Review | Not started
[Media Seek Slider](https://aria-at.w3.org/data-management/seek-slider) | In Review | Not started
[Modal Dialog](https://aria-at.w3.org/data-management/modal-dialog) | Approved | Not started
[Navigation Menu Button](https://aria-at.w3.org/data-management/menu-button-navigation) | Not Started | Not started
[Radio Group Example Using aria-activedescendant](https://aria-at.w3.org/data-management/radiogroup-aria-activedescendant)| in Review| Not started
[Toggle Button](https://aria-at.w3.org/data-management/toggle-button)| approved | In review

#### Four refactored plans in draft review

1. In-progress: [Rating Radio Group Example](https://www.w3.org/WAI/ARIA/apg/patterns/radio/examples/radio-rating/)
1. Blocked by JAWS setsize/posinset result conflicts: [Radio Group Example Using Roving tabindex](https://aria-at.w3.org/data-management/radiogroup-roving-tabindex)
1. Blocked: [Vertical Temperature Slider](https://aria-at.w3.org/data-management/vertical-temperature-slider):
    * NVDA results blocked by [app issue 1352](https://github.com/w3c/aria-at-app/issues/1352)
    * Test plan will need to be revised after resolution of [APG issue 3257](https://github.com/w3c/aria-practices/issues/3257)
1. On hold: [Disclosure Navigation Menu Example V25.03.06](https://aria-at.w3.org/test-review/163641): We will re-run after JAWS same-page link changes are released(expected in May).
    * Completed revisions to assertions for activate link test.
    * Re-run with JAWS after JAWS May update is released to capture accurate output.

#### Test plan updates in progress

* April 25 target: [Example Disclosure Navigation Menu with Top-Level Links | APG | WAI | W3C](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/examples/disclosure-navigation-hybrid/)

### Testing of Rating Radio Group

* Assign testers

### Re-run of JAWS for color viewer slider

* Check in on testing
* Why are there duplicate rows in test queue table?

### App issue 1367 - Prototyping decisions for manual testing on mobile

[Questions on Mobile ATs Screen Reader Capture approach · Issue #1367 · w3c/aria-at-app](https://github.com/w3c/aria-at-app/issues/1367)

### Capturing lessons learned from JAWS AT driver experience

* Vispero faced significant getting started challenges.
* Discuss plan for capturing lessons learned.

### Issue 1355 - Version of Bot used for a run

* Issue: [Improvement to AtVersion and AT minimum version · Issue #1355 · w3c/aria-at-app](https://github.com/w3c/aria-at-app/issues/1355)
* PR: [fix: \`releasedAt\` attribute-related fixes by howard-e · Pull Request #1356 · w3c/aria-at-app](https://github.com/w3c/aria-at-app/pull/1356)
* Review expected behaviors

### App issue 1162 - Automated updating of reports for new AT releases

* [Issue 1162 - UI for automatically starting automation runs with results for previous AT version](https://github.com/w3c/aria-at-app/issues/1162)
* Review [feedback provided by Isabel and matt](https://docs.google.com/document/d/1eGhwq3cqryaAikvIKnLgaAA6iTLZ_MWa28ZxmmtC3pA/edit?tab=t.0#heading=h.kghksqgdkv63)

### Issue 1212 - Sandbox testing of test plan changes

[Non-production testing for test plan changes · Issue #1212 · w3c/aria-at](https://github.com/w3c/aria-at/issues/1212)

## Meeting Resources

* [Minutes for this meeting](https://www.w3.org/2025/04/17-aria-at-minutes.html)
* [Calendar for ARIA-AT Community Group](https://www.w3.org/groups/cg/aria-at/calendar)
* [[All Meetings|Meetings]]