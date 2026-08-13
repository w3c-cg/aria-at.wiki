## Getting Started as a New Tester

To help run the tests that produce [AT Interop Reports](https://aria-at.w3.org/reports), you need to:
1. [[Be a member of the ARIA-AT Community Group (CG)|How-to-Join-the-ARIA-AT-Community-Group]]
2. Become an authorized tester so you can save test results in the ARIA-AT database; this requires participation in [[CG meetings|Meetings]].

## Testing Process Overview

1. In the [test queue](https://aria-at.w3.org/test-queue), an admin adds a run for a AT and browser combination for a test plan, e.g., run the button test plan with JAWS and Chrome.
2. At least two people are assigned and execute a test plan run.
3. There are three goals of running a plan:
    1. For each test in the plan, record the AT response for each AT command.
    2. Provide an answer (verdict) for each of several questions (assertions) about each AT response.
    3. Find any issues (errors or ommissions) that are in the test plan.
4. If there are conflicting AT responses or verdicts or issues are found, the community group works to resolve the conflicts and issues.
5. After any mistakes in the test plan have been corrected and all runs of the plan have yielded the same AT responses and verdicts, the admin marks the run final, which makes the test plan report eligible for publication.

Note:
* The ARIA-AT CG has developed three screen reader bots that eliminate much of the manual data collection work. People still need to check the bot's work, especially for new test plan runs.
* You can learn more about terms like "assertion", "verdict", and "test plan run" in the [[glossary]].

## Guidance for Executing a Test Plan

The test plans include detailed instructions. It is important to follow them as written. Following are details that are not included in the test plans.

### Commands with Multiple Key Sequences

Most commands in a test are a single key sequence, such as "Tab" or "Shift+Tab". However, some test have commands that are a sequence like:

>Ctrl+Opt+Shift+Down Arrow then Ctrl+Opt+Up Arrow

Or:

>Down Arrow then Down Arrow

When the command is a sequence, the response that needs to be recorded is all output for all keys in the sequence. For example, if the first press of "Down Arrow" yielded output of "List of 5 items" and the second press of "Down Arrow" yielded "Apples", then the output text box should include:

>List of 5 items
>Apples

### The "No output" Checkbox

After the specified command is executed, if the AT does not generate any output, i.e., a screen reader is silent, then check this box. This disables the edit field for recording output and enables the test runner to validate all fields are completed, even when the output text box is empty.

Note: It is important to verify that the screen reader is actually sending the command. Make sure, for instance, that there is not a keyboard configuration issue. For example, the VoiceOver command ctrl+opt+F3 requires the function keys to be configure to send F3, which is not the default on some keyboards.

### The "Command is untestable" Checkbox

When a screen reader command is expected to both move the screen reader cursor or focus and convey information, if the screen reader cursor or focus goes to the wrong place or doesnt move at all, then none of the assertions will be valid. When this happens, use this checkbox to mark the command untestable.

For example, imagine that:
1. The test says to execute a command that is intended to move to the previous control, and the previous control is a button named "Print".
2. The command actually moved focus to the next control, which is a button named "Run Setup".
3. There is an assertion that states "Role button is conveyed". The assertion is true but not valid because it is unknown what role would have been conveyed if focus moved to the "Print" button.
4. There is an assertion that the name "Print" is conveyed. The assertion is false but not valid because it is unknown what name would have been conveyed if focus moved to the "Print" button.

When a command is untestable, it is required to record a negative side effect with a "Severe" impact. Negative side effects are covered in the next section.

### Negative Side Effects

To be Wwritten

### Recording Screen Reader Output

Please avoid trying to type screen reader speech into the output text field. That can lead to errors that interfere with the system's ability to compare output collected by a bot with output collected by humans.

Most of the time, human testers only need to verify that output recorded by a bot matches the output observed when running a test manually. However, if there is no bot output or if the bot output is wrong, testers can use the speech history features of screen readers to accurately record screen reader responses to commands.

To accurately capture output, insert steps for starting and stopping speech recording into the test procedure as follows:
1. Ensure default screen reader settings are active.
1. Activate the button to open the test case window.
1. Press the "Run Setup" button in the test case window.
1. If a setting was specified (e.g., "browse mode" or "quick nav on") , ensure that setting is active.
1. Start recording speech.
1. Execute the specified command or command sequence.
1. Stop recording speech.
1. Close the test case window and record the output.

Note: if you leave the test case window open to execute another command, you will need to refresh the browser window before you can "Run Setup".

The following sections provide information about capturing speech history into the clipboard for supported screen readers.

### Capturing JAWS Speech History

You can use the Speech History function built into JAWS during a test:
1. Start by clearing the speech history with the command sequence Insert+Space followed by Shift+H.
1. execute the command or command sequence specified by the test.
1. * Capture output on the clipboard with the command sequence Insert+Space followed by Control+H.

### Capturing NVDA Speech History

NVDA includes a built-in Speech Viewer from which you can copy spoken output. However, you may find it more convenient to use the [Speech History add-on](https://github.com/jscholes/nvda-speech-history) during testing, as it includes a speech recording function driven by convenient hotkeys.

#### NVDA Built-In Speech Viewer

To use the NVDA Speech Viewer during a test:
1. Clear the speech viewer, if it is on,  by toggling it off in the NVDA menu -> Tools (Insert+N, choose Tools, Choose Speech Viewer).
1. Toggle the Speech Viewer on using the same item in the Tools menu.
1. execute the command or command sequence specified by the test.
1. Press Alt+Shift+Tab to reach the Speech Viewer window, or click inside it.
1. Copy the relevant output to the clipboard from the Speech Viewer's read-only text area.

#### NVDA Speech History Add-On

If the Speech History add-on isn't currently installed, you can obtain it from the "Available add-ons" tab of the Add-On Store (reachable via the NVDA menu under "Tools").

If you prefer to install it manually, download the latest NVDA add-on package from the [Speech History releases](https://github.com/jscholes/nvda-speech-history/releases) page.

Once installed, the recommended process is as follows:
1. Activate speech recording by pressing Insert+Shift+F11.
1. execute the command or command sequence specified by the test.
1. End speech recording by pressing Insert+Shift+F12, which will copy the captured speech output to the clipboard.

Note that the referenced shortcuts can be changed under the NVDA menu -> Preferences -> Input gestures... -> Speech category.

### Capturing VoiceOver Speech History

The Control+Option+Shift+C command built into VoiceOver copies the last spoken utterance to the clipboard. This is not particularly useful as most tests generate multiple utterances and there is no way to append additional utterances.

The [VoiceOver Recorder application](https://github.com/Prime-Access-Consulting/voiceover-recorder) developed as part of the ARIA-AT project is recommended as a more convenient alternative.

To build and install it, which is a technical process, follow the instructions in the README of the linked GitHub repository.

Once the application is successfully running, the recommended process is as follows:
1. Activate speech recording by pressing Command+Shift+R.
1. execute the command or command sequence specified by the test.
1. End speech recording by pressing Command+Shift+R again, which will copy the captured speech output to the clipboard.