## Agenda for December 17, 2025 Community Group Meeting

### Review agenda and next meeting dates

* Requests for changes to agenda?
* Next CG meetings: Wednesday Dec 17 and then Thursday January 8
* Next AT Driver Subgroup meeting: TBD

### Current status

* Ready to go to candidate: Checkbox Example (Two State) (candidate advancement blocked by app bug)
* Still working on first drafts of spinner and grid plans
* [Test plan update tracker in Google Sheets](https://docs.google.com/spreadsheets/d/14QIhQB9ufdUdZNhb3TNZzoZkGBq0oHawft-S5pm0ioY/edit?gid=0#gid=0)

#### 4 plans in draft review

In progress:
1. [Tabs with Automatic Activation](https://aria-at.w3.org/data-management/tabs-automatic-activation)
1. [Switch Example Using HTML Checkbox Input](https://www.w3.org/WAI/ARIA/apg/patterns/switch/examples/switch-checkbox/)
1. 14 Automated report updates

On hold:
1. [Rating Radio Group Example](https://www.w3.org/WAI/ARIA/apg/patterns/radio/examples/radio-rating/)
    * NVDA reports blocked by potential need to revise arrow key commands in test plans ([issue 1246](https://github.com/w3c/aria-at/issues/1246))

#### Coming next to draft review

* [Quantity Spin Button Example | APG | WAI | W3C](https://www.w3.org/WAI/ARIA/apg/patterns/spinbutton/examples/quantity-spinbutton/)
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

### App release 1.26.0

[Version 1.26.0 change log](https://github.com/w3c/aria-at-app/blob/development/CHANGELOG.md#1260-2025-12-11)

### Running tests for Switch Example Using HTML Checkbox Input

* JAWS: Run by Joe complete; waiting on results from Murray.
* NVDA:
    * Runs by Joe and Dean complete
    * Conflict resolution: Have Joe change untestable asertions to failing
* VoiceOver:
    * Runs by Joe and Dean complete.
    * No conflicts; it is a bug that app shows 4 conflicts in status.

### Running test plan for Tabs with Automatic Activation

* JAWS: Run by Lewis complete; Run by Hadi complete; [9 Conflicting JAWS results](https://aria-at.w3.org/test-queue/447/conflicts)
* Waiting on Hadi to resolve conflicts by adding excess verbosity side effects as discussed on Sep 18.
* NVDA and VoiceOver complete.

### Auto-update report reviews

* VoiceOver report for Accordion (V25.07.14 Candidate):
    * 60% complete by Joe
* JAWS report for Action Menu Button Example Using element.focus (V25.02.13 Candidate):
    * Next up that is ready for reviewer

### Request for change to alert test plan

[VoiceOver for macOS Changes Requested: "Trigger an alert" (Alert Example, Test 1, V24.04.26) for Candidate Report · Issue #1316 · w3c/aria-at](https://github.com/w3c/aria-at/issues/1316)

## Meeting Resources

* [Minutes for this meeting](https://www.w3.org/2025/12/11-aria-at-minutes.html)
* [Calendar for ARIA-AT Community Group](https://www.w3.org/groups/cg/aria-at/calendar)
* [[All Meetings|Meetings]]