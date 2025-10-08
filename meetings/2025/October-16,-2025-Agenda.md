## Agenda for October 16, 2025 Community Group Meeting

### Review agenda and next meeting dates

* Requests for changes to agenda?
* Next AT Driver Subgroup meeting: Monday October 20?
* Next CG meeting: Wednesday October 22

### Current status

* [Test plan update tracker in Google Sheets](https://docs.google.com/spreadsheets/d/14QIhQB9ufdUdZNhb3TNZzoZkGBq0oHawft-S5pm0ioY/edit?gid=0#gid=0)

#### 5 plans in draft review

In progress:
1. [Switch](https://aria-at.w3.org/data-management/switch)
1. [Switch Example Using HTML Checkbox Input](https://www.w3.org/WAI/ARIA/apg/patterns/switch/examples/switch-checkbox/)
1. [Tabs with Automatic Activation](https://aria-at.w3.org/data-management/tabs-automatic-activation)
1. [Tabs with Manual Activation](https://aria-at.w3.org/data-management/tabs-manual-activation)

On hold:
1. [Rating Radio Group Example](https://www.w3.org/WAI/ARIA/apg/patterns/radio/examples/radio-rating/)
    * NVDA reports blocked by potential need to revise arrow key commands in test plans ([issue 1246](https://github.com/w3c/aria-at/issues/1246))

#### Coming next to draft review

* [Checkbox Example (Two State) | APG | WAI | W3C](https://www.w3.org/WAI/ARIA/apg/patterns/checkbox/examples/checkbox/)
* [Quantity Spin Button Example | APG | WAI | W3C](https://www.w3.org/WAI/ARIA/apg/patterns/spinbutton/examples/quantity-spinbutton/)

#### 19 plans in candidate review

Plan | Vispero | Apple
--- | --- | ---
[Accordion Test Plan](https://aria-at.w3.org/data-management/accordion)|Not Started|Not Started
[Action Menu Button Example Using aria-activedescendant](https://aria-at.w3.org/data-management/menu-button-actions-active-descendant) | In Review | In Review
[Action Menu Button Example Using element.focus](https://aria-at.w3.org/data-management/menu-button-actions) | Not Started | Not Started
[Alert](https://aria-at.w3.org/data-management/alert)| Approved | In Review
[Color Viewer Slider](https://aria-at.w3.org/data-management/horizontal-slider) | in review | Not started
[Command Button](https://aria-at.w3.org/data-management/command-button)| Approved | In review
[Disclosure Navigation Menu Example](https://aria-at.w3.org/data-management/disclosure-navigation) | In Review | Not Started
[Disclosure of Answers to Frequently Asked Questions](https://aria-at.w3.org/data-management/disclosure-faq)|Not Started|Not Started
[Link Example 1 (span element with text content)](https://aria-at.w3.org/data-management/link-span-text)| Approved | In review
[Link Example 2 (img element with alt attribute)](https://aria-at.w3.org/data-management/link-img-alt) | Approved | Not started
[Link Example 3 (CSS :before content property on a span element)](https://aria-at.w3.org/data-management/link-css) |Approved| Not started
[Media Seek Slider](https://aria-at.w3.org/data-management/seek-slider) | In Review | Not started
[Modal Dialog](https://aria-at.w3.org/data-management/modal-dialog) | Approved | Not started
[Navigation Menu Button](https://aria-at.w3.org/data-management/menu-button-navigation) | Not Started | Not started
[Radio Group Example Using aria-activedescendant](https://aria-at.w3.org/data-management/radiogroup-aria-activedescendant)| Approved | Not started
[Radio Group Example Using Roving tabindex](https://aria-at.w3.org/data-management/radiogroup-roving-tabindex)|In Review|Not started
[Toggle Button](https://aria-at.w3.org/data-management/toggle-button)| approved | In review
[Switch Example Using HTML Button](https://www.w3.org/WAI/ARIA/apg/patterns/switch/examples/switch-button/)|Not Started|Not Started
[Vertical Temperature Slider](https://aria-at.w3.org/data-management/vertical-temperature-slider)|Not Started|Not Started

### Question about Disclosure Navigation Menu Example

* The test queue is now showing JAWS runs for Disclosure Navigation Menu Example.
* How did they get there?
* Is this the result of a bug?

### Issue 1576: Proposal to  open test runner in a new browser tab

[Issue 1576: Open test runner in a new browser tab and make "Save and Close" close the tab/window](https://github.com/w3c/aria-at-app/issues/1576)

### Running Switch test plan

* JAWS and NVDA complete
* VO complete by Joe and Elizabeth with:
    * [16 conflicting results in tests 5 and 6](https://aria-at.w3.org/test-queue/472/conflicts)
    * [Conflicts related to issue 1306: Feedback: "Request information about a switch that is off" (Switch Example, Test 5, V25.10.01)](https://github.com/w3c/aria-at/issues/1306#issue-3483548434)

### Running test plan for Tabs with Automatic Activation

* JAWS: Run by Lewis complete; Run by Hadi complete; [9 Conflicting JAWS results](https://aria-at.w3.org/test-queue/447/conflicts)
* Waiting on Hadi to resolve conflicts by adding excess verbosity side effects as discussed on Sep 18.
* NVDA and VoiceOver complete.

### Running test plan for Tabs with Manual Activation

* JAWS: run by Isabel in progress; Run by Joe complete; no conflicting results.
* VO:
    * Run by Joe complete; Run by Dean in progress; no conflicting results.
    * Needs test plan revision to resolve [Issue 1300: Feedback: "Navigate backwards into a tab list to a tab that is not selected" (Tabs with Manual Activation, Test 2, Command "'Control Option Left Arrow then Control Option Left Arrow'", V25.08.31)](https://github.com/w3c/aria-at/issues/1300)
* NVDA: run by Joe in progress; need one more tester.

### Updating reports to latest screen reader versions

* 6 VoiceOver automatic updates need manual review.
* If we have people available, explain procedure.

## Meeting Resources

* [Minutes for this meeting](https://www.w3.org/2025/10/16-aria-at-minutes.html)
* [Calendar for ARIA-AT Community Group](https://www.w3.org/groups/cg/aria-at/calendar)
* [[All Meetings|Meetings]]