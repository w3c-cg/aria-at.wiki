## Agenda for September 4, 2025 Community Group Meeting

### Review agenda and next meeting dates

* Requests for changes to agenda?
* Next AT Driver Subgroup meeting: Monday September 8
* Next CG meeting: Wednesday September 10

### Current status

* **This week, Accordion advanced to Candidate Review!!**
* [Test plan update tracker in Google Sheets](https://docs.google.com/spreadsheets/d/14QIhQB9ufdUdZNhb3TNZzoZkGBq0oHawft-S5pm0ioY/edit?gid=0#gid=0)

#### 7 plans in draft review

In progress:
1. [Disclosure of Answers to Frequently Asked Questions](https://aria-at.w3.org/data-management/disclosure-faq)
1. [Switch](https://aria-at.w3.org/data-management/switch)
1. [Switch Example Using HTML Button](https://www.w3.org/WAI/ARIA/apg/patterns/switch/examples/switch-button/)
1. [Tabs with Automatic Activation](https://aria-at.w3.org/data-management/tabs-automatic-activation)
1. [Tabs with Manual Activation](https://aria-at.w3.org/data-management/tabs-manual-activation)

On hold:
1. [Disclosure Navigation Menu Example V25.03.06](https://aria-at.w3.org/test-review/163641):
    * JAWS report blocked: To optimize manual tester efficiency, waiting on July JAWS update to get new behaviors.
    * Completed revisions to assertions for activate link test.
1. [Rating Radio Group Example](https://www.w3.org/WAI/ARIA/apg/patterns/radio/examples/radio-rating/)
    * NVDA reports blocked by potential need to revise arrow key commands in test plans ([issue 1246](https://github.com/w3c/aria-at/issues/1246))

#### Coming next to draft review

1. [Switch Example Using HTML Checkbox Input](https://www.w3.org/WAI/ARIA/apg/patterns/switch/examples/switch-checkbox/)

#### 17 plans in candidate review

Plan | Vispero | Apple
--- | --- | ---
[Accordion Test Plan](https://aria-at.w3.org/data-management/accordion)|Not Started|Not Started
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
[Vertical Temperature Slider](https://aria-at.w3.org/data-management/vertical-temperature-slider)|Not Started|Not Started

### What was solution to VO accordion conflics?

* On Aug 27, we discussed VoiceOver behavior related to letter quick nav keys when navigating out of the name field in accordion.
* For Dean, instead of performing quick nav, Safari was populating the name field when 'shift+b' was pressed.
* For the record, how was the conflicting result resolved?

### Running Disclosure of Answers to Frequently Asked Questions test plan

* JAWS and NVDA complete
* VO in progress by Joe and Murray; no conflicting results

### Running Switch test plan

* JAWS and NVDA complete
* VO in progress by Joe and Elizabeth; no conflicting results.

### Running test plan for Switch Example Using HTML Button

* JAWS: Joe assigned; bot results available for one more tester.
* NVDA: Joe assigned; bot results available for one more tester.
* VO: Joe and Dean assigned.

### Running test plan for Tabs with Automatic Activation

* NVDA complete.
* JAWS: in progress by Hadi and Lewis with [5 Conflicting JAWS results](https://aria-at.w3.org/test-queue/447/conflicts)
* VO: In progress by Joe and Murray with [4 conflicting VO results](https://aria-at.w3.org/test-queue/445/conflicts)

## Meeting Resources

* [Minutes for this meeting](https://www.w3.org/2025/09/04-aria-at-minutes.html)
* [Calendar for ARIA-AT Community Group](https://www.w3.org/groups/cg/aria-at/calendar)
* [[All Meetings|Meetings]]