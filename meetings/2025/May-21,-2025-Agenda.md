## Agenda for May 21, 2025 Community Group Meeting

### Review agenda and next meeting dates

* Requests for changes to agenda?
* Next meeting: Thursday May 29
* Next AT Driver Subgroup meeting: Monday June 9

### Current status

* Goal for June 30, 2025: 23 total candidate and recommended plans
* Current status: 15 candidate plans
* [Test plan update tracker in Google Sheets](https://docs.google.com/spreadsheets/d/14QIhQB9ufdUdZNhb3TNZzoZkGBq0oHawft-S5pm0ioY/edit?gid=0#gid=0)

#### 3 plans in draft review

1. In progress: [Rating Radio Group Example](https://www.w3.org/WAI/ARIA/apg/patterns/radio/examples/radio-rating/)
1. On hold: [Vertical Temperature Slider](https://aria-at.w3.org/data-management/vertical-temperature-slider):
    * NVDA results blocked by [app issue 1352](https://github.com/w3c/aria-at-app/issues/1352)
    * Test plan will need to be revised after resolution of [APG issue 3257](https://github.com/w3c/aria-practices/issues/3257), which is planned for May 29.
1. On hold: [Disclosure Navigation Menu Example V25.03.06](https://aria-at.w3.org/test-review/163641):
    * Completed revisions to assertions for activate link test.
    * Re-run with JAWS after JAWS July update is released to capture accurate output.

#### Coming next to draft review

* May 16 target: [Accordion](https://www.w3.org/WAI/ARIA/apg/patterns/accordion/examples/accordion/)
* Delayed to July (previously April 25 target): [Disclosure (Show/Hide) of Answers to Frequently Asked Questions](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/examples/disclosure-faq/)
* Delayed to July (previously May 2 target): [Disclosure (Show/Hide) of Image Description](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/examples/disclosure-image-description/)
* Delayed to July (previously May 16 target): [Disclosure (Show/Hide) Navigation Menu with Top-Level Links](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/examples/disclosure-navigation-hybrid/)

#### 15 plans in candidate review

Plan | Vispero | Apple
--- | --- | ---
[Action Menu Button Example Using aria-activedescendant](https://aria-at.w3.org/data-management/menu-button-actions-active-descendant) | In Review | In Review
[Action Menu Button Example Using element.focus](https://aria-at.w3.org/data-management/menu-button-actions) | Not Started | Not Started
[Alert](https://aria-at.w3.org/data-management/alert)| Approved | In Review
[Color Viewer Slider](https://aria-at.w3.org/data-management/horizontal-slider) | in review | Not started
[Command Button](https://aria-at.w3.org/data-management/command-button)| Approved | In review
[Disclosure Navigation Menu Example](https://aria-at.w3.org/data-management/disclosure-navigation) | In Review | Not Started
[Link Example 1 (span element with text content)](https://aria-at.w3.org/data-management/link-span-text)| Approved | In review
[Link Example 2 (img element with alt attribute)](https://aria-at.w3.org/data-management/link-img-alt) | Approved | Not started
[Link Example 3 (CSS :before content property on a span element)](https://aria-at.w3.org/data-management/link-css) | In Review | Not started
[Media Seek Slider](https://aria-at.w3.org/data-management/seek-slider) | In Review | Not started
[Modal Dialog](https://aria-at.w3.org/data-management/modal-dialog) | Approved | Not started
[Navigation Menu Button](https://aria-at.w3.org/data-management/menu-button-navigation) | Not Started | Not started
[Radio Group Example Using aria-activedescendant](https://aria-at.w3.org/data-management/radiogroup-aria-activedescendant)| Approved | Not started
[Radio Group Example Using Roving tabindex](https://aria-at.w3.org/data-management/radiogroup-roving-tabindex)|In Review|Not started
[Toggle Button](https://aria-at.w3.org/data-management/toggle-button)| approved | In review

### Re-run of JAWS for color viewer slider

* Check-in on progress
* [4 conflicts in JAWS results for Color Viewer Slider V24.12.04](https://aria-at.w3.org/test-queue/383/conflicts)
* Related to min and max announcement.
* Need to validate Hadi's results.

### PR 1245 - Accordion test plan

* Need to make decisions about some assertion priorities
* [See comment on PR](https://github.com/w3c/aria-at/pull/1245#issuecomment-2898179753)
* [Preview of accordion test plan](https://deploy-preview-1245--aria-at.netlify.app/review/accordion)

### Issue 1389 - Recording AT/Browser versions for runs started with bots

[Updating bot run AT/browser version info · Issue #1389 · w3c/aria-at-app](https://github.com/w3c/aria-at-app/issues/1389#issuecomment-2881677859)

### Issue 1246 - Arrow keys in NVDA test plans

Next step for [Review/update NVDA browse mode arrow commands in all radio test plans · Issue #1246 · w3c/aria-at](https://github.com/w3c/aria-at/issues/1246).

### Issue 1298 - Inconsistent VO behavior

[Issue #1298 - VoiceOver Bot / any browser - Expected button states are inconsistent in Disclosure Nav tests](https://github.com/w3c/aria-at-app/issues/1298)

## Meeting Resources

* [Minutes for this meeting](https://www.w3.org/2025/05/21-aria-at-minutes.html)
* [Calendar for ARIA-AT Community Group](https://www.w3.org/groups/cg/aria-at/calendar)
* [[All Meetings|Meetings]]