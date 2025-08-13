## Agenda for Auguest 13, 2025 Community Group Meeting

### Review agenda and next meeting dates

* Requests for changes to agenda?
* Next CG meeting: Thursday August 21
* Next AT Driver Subgroup meeting: Monday September 8

### Current status

* 2025 year-end goal: TBD 
* [Test plan update tracker in Google Sheets](https://docs.google.com/spreadsheets/d/14QIhQB9ufdUdZNhb3TNZzoZkGBq0oHawft-S5pm0ioY/edit?gid=0#gid=0)

#### 5 plans in draft review

1. In progress: [Vertical Temperature Slider](https://aria-at.w3.org/data-management/vertical-temperature-slider)
1. In progress: [Accordion Test Plan](https://aria-at.w3.org/data-management/accordion)
1. In progress: [Tabs with Automatic Activation](https://aria-at.w3.org/data-management/tabs-automatic-activation)
1. On hold: [Rating Radio Group Example](https://www.w3.org/WAI/ARIA/apg/patterns/radio/examples/radio-rating/)
    * NVDA reports blocked by potential need to revise arrow key commands in test plans ([issue 1246](https://github.com/w3c/aria-at/issues/1246))
1. On hold: [Disclosure Navigation Menu Example V25.03.06](https://aria-at.w3.org/test-review/163641):
    * JAWS report blocked: To optimize manual tester efficiency, waiting on July JAWS update to get new behaviors.
    * Completed revisions to assertions for activate link test.

#### Coming next to draft review

1. [Disclosure of Answers to Frequently Asked Questions](https://aria-at.w3.org/data-management/disclosure-faq)
1. [Tabs with Manual Activation](https://aria-at.w3.org/data-management/tabs-manual-activation)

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

### Running vertical temperature slider test plan

1. [Conflicting JAWS results](https://aria-at.w3.org/test-queue/434/conflicts#main)
    * Isa and Joe recorded different output.
    * Using different versions: Isa March release, Joe July release.
1. [Conflicting NVDA results](https://aria-at.w3.org/test-queue/433/conflicts)
    * Matching responses; Potential assertion verdict mistakes.
    * Discuss using untestable for Test 2: Navigate backwards to a slider
1. [Conflicting VO results](https://aria-at.w3.org/test-queue/432/conflicts)
* Matching responses; Potential assertion verdict mistakes.
* Discuss which side effect description to use in the final report.

### Running accordion test plan

* [Issue 1269: Conflicting JAWS results: "Navigate backwards to an expanded accordion header" (Accordion, Test 2, Command "'Shift Tab' (PC cursor active)"](https://github.com/w3c/aria-at/issues/1269#issue-3240186747)
* Conflicting JAWS result in test 7: matching output, potential verdict error.
* Conflicting VO results: Can be resolved withuse of the new untestable feature
* NVDA conflict: [Issue #1270: "Navigate backwards to an expanded accordion header" (Accordion, Test 2](https://github.com/w3c/aria-at/issues/1270)
* NVDA conflict: Issue 1271: ["Request information about an expanded accordion header" (Accordion, Test 5](https://github.com/w3c/aria-at/issues/1271)

### Running tabs with automatic activation test plan

[Issue 1273: Can't submit results for "Navigate forwards to a tab panel" (Tabs with Automatic Activation, Test 13)](https://github.com/w3c/aria-at/issues/1273)

### Piloting android test runner prototype

[Android Results Capture Prototype Workflow · w3c/aria-at-app Wiki](https://github.com/w3c/aria-at-app/wiki/Android-Results-Capture-Prototype-Workflow)

## Meeting Resources

* [Minutes for this meeting](https://www.w3.org/2025/08/13-aria-at-minutes.html)
* [Calendar for ARIA-AT Community Group](https://www.w3.org/groups/cg/aria-at/calendar)
* [[All Meetings|Meetings]]