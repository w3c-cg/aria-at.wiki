## Agenda for October 23, 2024 Community Group Meeting

### Review agenda and next meeting dates

* Requests for changes to agenda?
* Next Community Group Meeting: Thursday October 31
* (Maybe??) Next AT Driver Subgroup meeting: Monday November 4 (Note: Matt not available due to travel)

### Current status

Goals:
* 6 recommended plans by September 30.
* Total of 10 Recommended + 10 in Candidate Review by December 31.

Status: Behind schedule

#### 7 refactored plans in candidate review

Plan | Vispero | Apple
--- | --- | ---
[Alert](https://aria-at.w3.org/data-management/alert)| Approved | In Review
[Command Button](https://aria-at.w3.org/data-management/command-button)| Approved | In review
[Link Example 1 (span element with text content)](https://aria-at.w3.org/data-management/link-span-text)| Approved | In review
[Toggle Button](https://aria-at.w3.org/data-management/toggle-button)| approved | In review
[Modal Dialog](https://aria-at.w3.org/data-management/modal-dialog) | Approved | Not started
[Radio Group Example Using aria-activedescendant](https://aria-at.w3.org/data-management/radiogroup-aria-activedescendant)| in Review| Not started
[Color Viewer Slider](https://aria-at.w3.org/data-management/horizontal-slider) | in review | Not started

#### Three refactored plans in draft review

1. [Action Menu Button Example Using aria-activedescendant](https://aria-at.w3.org/data-management/menu-button-actions-active-descendant)
1. [Navigation Menu Button](https://aria-at.w3.org/data-management/menu-button-navigation)
1. [Disclosure Navigation Menu Example](https://aria-at.w3.org/data-management/disclosure-navigation)

#### Refactor in progress

1. [Action Menu Button Example Using element.focus](https://aria-at.w3.org/data-management/menu-button-actions)
1. [Radio Group Example Using Roving tabindex](https://aria-at.w3.org/data-management/radiogroup-roving-tabindex)

### Testing action menu button with activeDescendant

[Test plan for Action Menu Button Example Using aria-activedescendant](https://aria-at.w3.org/data-management/menu-button-actions-active-descendant)

Issues to resolve:
* [Issue 1144: Priority of posinset and setsize assertions in test 5 "Open a menu to the last item" (Action Menu Button Example Using aria-activedescendant, V24.09.18)](https://github.com/w3c/aria-at/issues/1144)
* [Conflicting results for test 6 "Request information about a menu item" (Action Menu Button Example Using aria-activedescendant, V24.08.12) · Issue #1109 · w3c/aria-at](https://github.com/w3c/aria-at/issues/1109)

### Testing Disclosure Navigation Menu

[Test plan for Disclosure Navigation Menu Example](https://aria-at.w3.org/data-management/disclosure-navigation)

Issues to resolve:
* [Conflicting results for test 2 "Navigate backwards to a collapsed disclosure button" (Disclosure Navigation Menu Example, V24.07.31) · Issue #1099 · w3c/aria-at](https://github.com/w3c/aria-at/issues/1099)
* [Conflicting results for test 5 "Request information about a collapsed disclosure button" (Disclosure Navigation Menu Example, V24.08.12) · Issue #1113 · w3c/aria-at](https://github.com/w3c/aria-at/issues/1113)
* [Conflicting VoiceOver results for test 5 "Request information about a collapsed disclosure button" (Disclosure Navigation Menu Example, V24.08.12) · Issue #1114 · w3c/aria-at](https://github.com/w3c/aria-at/issues/1114)
* [Conflicting results for test 6 "Request information about an expanded disclosure button" (Disclosure Navigation Menu Example, V24.08.12) · Issue #1115 · w3c/aria-at](https://github.com/w3c/aria-at/issues/1115)
* [Conflicting results for test 11 "Navigate to an expanded disclosure button from a link in the associated dropdown" (Disclosure Navigation Menu Example, V24.07.31) · Issue #1100 · w3c/aria-at](https://github.com/w3c/aria-at/issues/1100)
* [Conflicting VoiceOver results for test 12 "Navigate from a collapsed disclosure button to a link in a dropdown" (Disclosure Navigation Menu Example, V24.08.12) · Issue #1116 · w3c/aria-at](https://github.com/w3c/aria-at/issues/1116)
* [Conflicting results for test 15 "Activate a link in a dropdown" (Disclosure Navigation Menu Example, V24.07.31) · Issue #1101 · w3c/aria-at](https://github.com/w3c/aria-at/issues/1101)

### Testing navigation menu button

[Test Plan for Navigation Menu Button](https://aria-at.w3.org/data-management/menu-button-navigation)

Issues to resolve:
* [Conflicting VoiceOver results for test 3 "Request information about a menu button" (Navigation Menu Button, V24.10.12) · Issue #1136 · w3c/aria-at](https://github.com/w3c/aria-at/issues/1136)
* [Conflicting VoiceOver results for test 5 "Open a menu to the last item" (Navigation Menu Button, V24.10.12) · Issue #1137 · w3c/aria-at](https://github.com/w3c/aria-at/issues/1137)

## Meeting Resources

* [Minutes for this meeting](https://www.w3.org/2024/10/23-aria-at-minutes.html)
* [Calendar for ARIA-AT Community Group](https://www.w3.org/groups/cg/aria-at/calendar)
* [[All Meetings|Meetings]]