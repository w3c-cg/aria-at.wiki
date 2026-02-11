## Agenda for January 28, 2026 Community Group Meeting

### Review agenda and next meeting dates

* Requests for changes to agenda?
* Next CG meeting: Wednesday February 11
* Next AT Driver Subgroup meeting: TBD

### Current interop reporting status
* Still working on refactor of grid test plan.
* [Test plan update tracker in Google Sheets](https://docs.google.com/spreadsheets/d/14QIhQB9ufdUdZNhb3TNZzoZkGBq0oHawft-S5pm0ioY/edit?gid=0#gid=0)

#### plans in draft review

In progress:
1. [Checkbox (Two State)](https://aria-at.w3.org/data-management/apg/checkbox)
1. [Quantity Spin Button](https://aria-at.w3.org/data-management/apg/quantity-spin-button)
1. [Switch Example Using HTML Checkbox Input](https://www.w3.org/WAI/ARIA/apg/patterns/switch/examples/switch-checkbox/)
1. [Tabs with Automatic Activation](https://aria-at.w3.org/data-management/tabs-automatic-activation)
1. 14 Automated report updates

On hold:
1. [Rating Radio Group Example](https://www.w3.org/WAI/ARIA/apg/patterns/radio/examples/radio-rating/)
    * NVDA reports blocked by potential need to revise arrow key commands in test plans ([issue 1246](https://github.com/w3c/aria-at/issues/1246))

#### Coming next to draft review

* Simple data grid

#### 18 plans in candidate review

Plan | Vispero | Apple
--- | --- | ---
[Accordion](https://aria-at.w3.org/data-management/accordion)|Not Started|Not Started
[Action Menu Button Example Using aria-activedescendant](https://aria-at.w3.org/data-management/menu-button-actions-active-descendant) | In Review | In Review
[Action Menu Button Example Using element.focus](https://aria-at.w3.org/data-management/menu-button-actions) | Not Started | Not Started
[Alert](https://aria-at.w3.org/data-management/alert)| Approved | In Review
[Color Viewer Slider](https://aria-at.w3.org/data-management/horizontal-slider) | in review | Not started
[Command Button](https://aria-at.w3.org/data-management/command-button)| Approved | In review
[Disclosure Navigation Menu Example](https://aria-at.w3.org/data-management/disclosure-navigation) | In Review | Not Started
[Disclosure of Answers to Frequently Asked Questions](https://aria-at.w3.org/data-management/disclosure-faq)|Not Started|Not Started
[Media Seek Slider](https://aria-at.w3.org/data-management/seek-slider) | In Review | Not started
[Modal Dialog](https://aria-at.w3.org/data-management/modal-dialog) | Approved | Not started
[Navigation Menu Button](https://aria-at.w3.org/data-management/menu-button-navigation) | Not Started | Not started
[Radio Group Example Using aria-activedescendant](https://aria-at.w3.org/data-management/radiogroup-aria-activedescendant)| Approved | Not started
[Radio Group Example Using Roving tabindex](https://aria-at.w3.org/data-management/radiogroup-roving-tabindex)|In Review|Not started
[Switch](https://aria-at.w3.org/data-management/switch)|Not Started|Not Started
[Switch Example Using HTML Button](https://www.w3.org/WAI/ARIA/apg/patterns/switch/examples/switch-button/)|Not Started|Not Started
[Tabs with Manual Activation](https://aria-at.w3.org/data-management/tabs-manual-activation)|Not Started|Not Started
[Toggle Button](https://aria-at.w3.org/data-management/toggle-button)| approved | In review
[Vertical Temperature Slider](https://aria-at.w3.org/data-management/vertical-temperature-slider)|Not Started|Not Started

### Checkbox test plan status

* VO in progress, JAWS and NVDA complete.
* VO runs by Dean and Joe complete.
* [4 results conflicts in VoiceOver tests 1 and 3](https://aria-at.w3.org/test-queue/560/conflicts)
* Question for Dean: Did you capture output after first press of ctrl+opt+rightArrow?

### Quantity spin button test plan status

* Current version: [Quantity Spin Button Example Test Plan V25.12.16](https://aria-at.w3.org/test-review/163676)
* JAWS and NVDA: Bots have bug. No estimate on fix yet.
* JAWS: Run by Joe complete; need one more tester.
* NVDA: Run by Joe complete; need one more tester.
* VO: Run by Murray complete; waiting on results from Dean.

### Update on test plan for switch using checkbox

* Was previously blocked by app issues related to resolution of conflicting results.
* App Issues are now resolved.
* All testing is complete.
* Before advancing to candidate, need to resolve one issue
* [Test Plan Feedback: Remove Enter from VO commands for "Operate a switch", tests 7 and 8 in "Switch Example Using HTML Checkbox Input V25.10.06" · Issue #1361 · w3c/aria-at](https://github.com/w3c/aria-at/issues/1361)

### Auto-update report reviews

* No action needed this week; Matt reviewing and finalizing reports.
* Joe has validated 10 of 13 JAWS runs
    
### Request for change to alert test plan

[VoiceOver for macOS Changes Requested: "Trigger an alert" (Alert Example, Test 1, V24.04.26) for Candidate Report · Issue #1316 · w3c/aria-at](https://github.com/w3c/aria-at/issues/1316)


## Meeting Resources

* [Minutes for this meeting](https://www.w3.org/2026/01/28-aria-at-minutes.html)
* [Calendar for ARIA-AT Community Group](https://www.w3.org/groups/cg/aria-at/calendar)
* [[All Meetings|Meetings]]