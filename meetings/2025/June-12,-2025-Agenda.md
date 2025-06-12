## Agenda for June 12, 2025 Community Group Meeting

### Review agenda and next meeting dates

* Requests for changes to agenda?
* Next meeting: Wednesday June 18
* No meeting Thursday June 26
* Next AT Driver Subgroup meeting: Monday July 14

### Current status

* Goal for June 30, 2025: 23 total candidate and recommended plans
* Current status: 15 candidate plans
* [Test plan update tracker in Google Sheets](https://docs.google.com/spreadsheets/d/14QIhQB9ufdUdZNhb3TNZzoZkGBq0oHawft-S5pm0ioY/edit?gid=0#gid=0)

#### 4 plans in draft review
1. In progress: [Accordion Test Plan](https://aria-at.w3.org/data-management/accordion)
1. On hold: [Rating Radio Group Example](https://www.w3.org/WAI/ARIA/apg/patterns/radio/examples/radio-rating/)
    * NVDA reports blocked by potential need to revise arrow key commands in test plans ([issue 1246](https://github.com/w3c/aria-at/issues/1246))
1. On hold: [Vertical Temperature Slider](https://aria-at.w3.org/data-management/vertical-temperature-slider):
    * Needed test plan revisions blocked by [APG issue 3257](https://github.com/w3c/aria-practices/issues/3257), which is planned for June 17.
    * NVDA results blocked by [app issue 1352](https://github.com/w3c/aria-at-app/issues/1352)
1. On hold: [Disclosure Navigation Menu Example V25.03.06](https://aria-at.w3.org/test-review/163641):
    * JAWS report blocked: To optimize manual tester efficiency, waiting on July JAWS update to get new behaviors.
    * Completed revisions to assertions for activate link test.

#### Coming next to draft review

* June 10 target: [Example of Tabs with Automatic Activation](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/examples/tabs-automatic/)
* Due to concerns with APG example, decided to delay [Date Picker Spin Button Example](https://www.w3.org/WAI/ARIA/apg/patterns/spinbutton/examples/datepicker-spinbuttons/).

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
[Link Example 3 (CSS :before content property on a span element)](https://aria-at.w3.org/data-management/link-css) |Approved| Not started
[Media Seek Slider](https://aria-at.w3.org/data-management/seek-slider) | In Review | Not started
[Modal Dialog](https://aria-at.w3.org/data-management/modal-dialog) | Approved | Not started
[Navigation Menu Button](https://aria-at.w3.org/data-management/menu-button-navigation) | Not Started | Not started
[Radio Group Example Using aria-activedescendant](https://aria-at.w3.org/data-management/radiogroup-aria-activedescendant)| Approved | Not started
[Radio Group Example Using Roving tabindex](https://aria-at.w3.org/data-management/radiogroup-roving-tabindex)|In Review|Not started
[Toggle Button](https://aria-at.w3.org/data-management/toggle-button)| approved | In review

### Re-run JAWS report for color viewer slider

* Check-in on progress
* [4 conflicts in JAWS results for Color Viewer Slider V24.12.04](https://aria-at.w3.org/test-queue/383/conflicts)
* Related to min and max announcement.
* Need to validate Hadi's results.

### Issue 1246 - Arrow keys in NVDA test plans

* Blocking NVDA reporting for all radio plans
* [Review/update NVDA browse mode arrow commands in all radio test plans · Issue #1246 · w3c/aria-at](https://github.com/w3c/aria-at/issues/1246).
* Check-in on re-running NVDA report for Radio Group Example Using aria-activedescendant

### Re-run of JAWS report for Radio Group Example Using Roving tabindex

* Discovered that previously recorded failures are no longer reproduceable.
* Check-in on progress

### Run of accordion test plan

* Assign testers

### Issue 1389 - Recording AT/Browser versions for runs started with bots

[Updating bot run AT/browser version info · Issue #1389 · w3c/aria-at-app](https://github.com/w3c/aria-at-app/issues/1389#issuecomment-2881677859)

## Meeting Resources

* [Minutes for this meeting](https://www.w3.org/2025/06/12-aria-at-minutes.html)
* [Calendar for ARIA-AT Community Group](https://www.w3.org/groups/cg/aria-at/calendar)
* [[All Meetings|Meetings]]