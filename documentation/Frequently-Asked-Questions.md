## How can I learn more about the problems ARIA-AT aims to solve?

If you have already watched the introduction video on the [ARIA-AT Home
page](https://aria-at.w3.org/), then:

-   Read \[\[How Gaps in Assistive Technology Interoperability Hinder
    Inclusion\]\]

-   Read the community group’s \[\[Working Mode\]\]

-   Read the [draft assistive technology automation protocol
    explainer](https://github.com/bocoup/aria-at-automation).

## If ARIA-AT succeeds, won’t it make all screen readers the same and kill screen reader competition?

No, just like interoperable browsers are not identical, interoperable
screen readers won’t be identical. ARIA-AT doesn’t aim to change the
distinguishing characteristics of screen readers. When ARIA-AT achieves
success for screen readers, participating screen readers will, by
default, equally convey accessibility semantics that have been deemed
necessary. The semantics may be conveyed differently by different screen
readers, but the meaning of what is conveyed will be equivalent.

In fact, since the automated testing infrastructure being built for
ARIA-AT will reduce the overhead and time required for screen reader
quality assurance, we expect ARIA-AT to foster screen reader feature
innovation that was not previously practical.

## What is the timetable for ARIA-AT?

By the end of 2023, the community group aims to provide a stable and
mature test suite for five screen readers: NVDA, JAWS, VoiceOver on
macOS, VoiceOver on iOS, and TalkBack on Android. The test suite will
cover all examples in the ARIA Authoring Practices Guide (APG) and all
semantics defined by the ARIA specification and be run in most popular
browsers.

Progress drafting test plans for the APG examples and ARIA attributes is
tracked in the [coverage
report](https://github.com/w3c/aria-at/blob/master/metrics/coverage.md).

Beyond 2023, we plan to increase the scope to include additional screen
readers and other kinds of assistive technologies. Enabling assistive
technology interoperability is a large, ongoing endeavor that requires
industry-wide collaboration and support.

## Why is ARIA-AT focusing on only five screen readers at this time?

Currently, we are focused on test plans that cover APG examples for
NVDA, JAWS, and VoiceOver on macOS. Assuming sufficient progress, we
will start work on VoiceOver on iOS and TalkBack

in the second half of 2022.

With a project of this magnitude, keeping the scope manageable is
critical to success. We are starting with desktop screen readers because
improving their interoperability appears to offer the greatest benefit
with the fewest risks. Desktop screen readers present the richest set of
interoperability problems, browser expectations are clearly defined by
ARIA, much of the stack has publicly available source code, and there
are multiple potential paths toward automation.

## Where are the tests being written?

Test plans are developed in this w3c/aria-at repository. Development
work is tracked on the [test plan development project
board](https://github.com/w3c/aria-at/projects/1). All draft tests plans
merged to the main branch can be viewed on the [test plan review
page](https://w3c.github.io/aria-at/build/).

## What opportunities are available to people who want to help?

You can learn about community group work streams and opportunities to
help on our page about \[\[Contributing to the ARIA and Assistive
Technologies Project\]\].

## When does the community group meet?

Each workstream has a separate meeting schedule described on the
\[\[Meetings\]\] page. The primary community group meeting where test
plans are discussed is weekly on Thursdays. Meetings are announced on
the [public aria-at mailing
list](https://lists.w3.org/Archives/Public/public-aria-at/), and agendas
are posted on the \[\[Meetings\]\] page.

## How can I ask questions or provide feedback?

-   To provide feedback on a draft test plan, [raise an issue in the
    aria-at
    repository](https://github.com/w3c/aria-at/issues/new?assignees=&labels=tests+feedback&template=test-feedback.md&title=Feedback+on+test%3A).
    For test plans that are in the [test
    queue](https://aria-at.w3.org/test-queue), each test page includes a
    raise issue link. [Test plan
    reports](https://aria-at.w3.org/reports) also include a raise issue
    link for each test.

-   To provide feedback on the aria-at-w3.org web site, [raise an issue
    in the aria-at-app
    repository](https://github.com/w3c/aria-at-app/issues/new).

-   Other questions may be asked via an [aria-at
    issue](https://github.com/w3c/aria-at/issues/new?assignees=&labels=tests+feedback&template=test-feedback.md&title=Feedback+on+test%3A)
    or by sending email to the [public aria-at mailing
    list](mailto:public-aria-at@w3.org).


