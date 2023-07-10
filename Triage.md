# Guidelines for triage

## Primary triage

<!--ALL-LABELS-->
The process of triaging new incoming bugs consists of processing the list of [bugs with none of the classification labels](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+-label%3A%22in+triage%22+-label%3Aframework+-label%3Aengine+-label%3Atool+-label%3Aplugin+-label%3Apackage+-label%3A%22will+need+additional+triage%22+-label%3Aplatform-web+-label%3A%22a%3A+desktop%22+-label%3A%22team%3A+infra%22+-label%3A%22waiting+for+customer+response%22+-label%3Aplatform-android+-label%3Aplatform-ios+-label%3Anews_toolkit+sort%3Aupdated-desc) as described in this section, so as to make that list empty.

### General

To triage an issue, first look at the bug report, and try to understand what the described problem is. Edit the original comment to remove boilerplate that the bug reporter didn't remove. Edit the original comment to add backticks (\`\`\`) around blocks of stack traces, code, the output of shell scripts like `flutter doctor`, etc. Ensure that the title is a meaningful summary of the issue. These changes make the bug much easier to manage.

If their report is **unclear**, doesn't give sufficient steps to reproduce, or is otherwise lacking in sufficient detail for us to act on it, add a polite comment asking for additional information, add the `waiting for customer response` label, then skip the remaining steps.

If the bug is **still unclear** -- we have previously asked for more detail, and the bug reporter has had a chance to provide additional feedback, but has not been able to do so in a way that makes the bug actionable -- either apologize for us not being able to fix it and then close the bug, or add the `waiting for customer response` label, depending on your confidence that the reporter will be able to eventually provide sufficient detail. Then, skip the remaining steps. It is fine to be aggressive in closing bugs where the issue is not clear, because we have plenty of other issues where the bug _is_ clear and there's really no value to us in having low-quality bugs open in our bug database.

If the issue describes something that you know for a fact has been **fixed** since the bug report was filed, add a cheerful comment saying so, close the issue, and skip the remaining steps.

If the bug is **clear enough** for us to act on it, continue with the following steps. To reach this step, the bug should be actionable, with clear steps to reproduce the problem. We have enough bugs filed that we will not run out of work any time soon; therefore, it is reasonable to be quite aggressive in establishing if a bug is sufficiently clear.

#### Artifacts

Ideally every issue would have a sample app that demonstrated the problem.

Performance bugs should have timeline traces.

Crashes should have crash logs with a Flutter version so that the [flutter-symbolizer-bot](https://github.com/flutter-symbolizer-bot) can do its work (see also [[Crashes]]).

#### What makes an issue actionable

An _actionable_ issue is one for which it is easy to determine if a particular PR means the issue can be closed or not. Issues whose descriptions are vague, or that express a general malaise or general desire, issues that specify a failure mode but no steps to reproduce the problem, and other issues where the nature of the problem is not clear and where it would be difficult to determine if any particular change could actually fix the problem, should be closed.

One example of an unactionable issue is one with such vaguely described symptoms that lots of people claim to have the same problem even when their described situations differ in mutually exclusive ways.

As a project with literally thousands of open issues, we are not lacking in feedback. Time that would be spent trying to understand an unclear issue could be more effectively spent on a bug with a clear description. Unactionable bugs are simply not valuable enough to keep around when we have many actionable bugs already. Indeed, given how such issues are likely to affect search results, confuse new users filing issues, or attract hostile comments due to remaining open for a long time, they may literally have a negative value to the project.

#### Unactionable bugs with unusual symptoms

As discussed above, if a filed issue is unactionable due to vagueness or a lack of steps to reproduce, it should be closed, because we're never going to get to it if we don't know what the problem is given that we have many, _many_ other bugs that we _can_ make progress on today.

In the specific case of a bug with unclear steps to reproduce but very specific symptoms, we like to leave the issue open so that other people having the same problem can congregate together and maybe together we can figure out the underlying cause. This only applies to issues that have very specific symptoms like a specific and unusual crash signature, a specific and unusual error message, or other unusual and recognizable symptoms, and where some effort was made on the part of the bug reporter to determine the cause (even if that effort was ultimately futile).

### Duplicates

If you recognize that this bug is a duplicate of an existing bug, add a reference to that bug in a comment, then close the bug. Skip the remaining steps. As you triage more and more bugs you will become more and more familiar with the existing bugs and so you will get better and better at marking duplicates in this way.

When closing the duplicate bug, the github issue tracker does not copy the list of people being notified on the closed bug into the original bug. This can matter, especially when asking on the original bug for things like reproduction steps. Consider cc'ing the author of the duplicate issue into the original issue, especially if we're still trying to determine reproduction steps for the issue.

### Requests for help (documentation issues)

If the bug report is a question, then it probably belongs in Stack Overflow or on our #help channel or some other forum for getting help. However, if it appears that the reporter did try to read our documentation to find the answer, and failed, or, if you look in our documentation and find it is inadequate here, then please consider it a documentation bug (and update the summary accordingly). 

If you are confident our official documentation (on flutter.dev or api.flutter.dev) fully answers their question, then provide a link to the relevant page and close the issue, being very polite and asking them to reopen if the documentation is not sufficiently clear for them.

### Labels

**General rule: The more labels an issue has, the better!** _See also: [List of labels](https://github.com/flutter/flutter/labels)_

Some labels are used to track the flow of issues from the time they're filed until they're assigned to a specific team for execution. You should use these to track the state of an issue through your first-level triage process. These are:

  * `in triage`: You are presently looking at an issue and trying to determine what other labels you should give it.
  * `assigned for triage`: The issue is assigned to a domain expert for further triage.
  * `has reproducible steps`: The issue has a reproducible case or test, Flutter doctor output, and usable stack traces if appropriate. It is actionable in the sense that it can be routed to a domain team for action.
  * `needs repro info`: We need more reproduction steps in order to be able to act on this issue.
  * `workaround available`: A workaround is available to overcome the issue until it is properly addressed. Read more about [providing workarounds](https://github.com/flutter/flutter/wiki/Issue-hygiene#comments-providing-workarounds).
  * `will need additional triage`: Assign this if you don't know how to route it to a team.

Label the issue based on what area of the project the bug relates to:

<!--ALL-LABELS-->
- If it's a bug with the underlying engine, add `engine`  and optionally one of the labels with the "e:" prefix.
- If it's a bug with the Flutter framework, add `framework` and optionally one of the labels with the "f:" prefix, especially:
   - If it's specific to Material widgets, include the `f: material` label.
   - If it's specific to iOS widgets, include the `f: cupertino` label.
- If it's a bug with a first-party package (including plugin packages), add `package` and the relevant label with the "p:" prefix.
- If it's a bug with the "flutter" tool, add `tool` and optionally one of the labels with the "t:" prefix.
- If it's specific to writing desktop Windows, macOS, Linux, or Web apps with Flutter, add the `a: desktop` label.
- If it's related to a specific platform, add one of the "platform" labels. In particular, issues involving the Web backend should have the `platform-web` label.
- If it's related to the news_toolkit repo, add the `news_toolkit` label.
- If it's related to our testing infrastructure (LUCI, Cocoon, devicelab, Cirrus, etc), add the `team: infra` label.

Bugs relating to the developer tools should be moved to the `flutter/devtools` repo, unless it looks like the first step is a change to the core parts of Flutter (in which case it should receive the `d: devtools` label as well as the pertinent labels for where the work should occur). Issues tagged with `d: devtools` or moved to the `flutter/devtools` repo will be triaged as described by [flutter/devtools/wiki/Triage](https://github.com/flutter/devtools/wiki/Triage).

Bugs relating to the IDEs should be moved to the `flutter/flutter-intellij` repo, unless it looks like the first step is a change to the core parts of Flutter (in which case it should receive the `d: intellij` label as well as the pertinent labels for where the work should occur).
Issues tagged with `d: intellij` will be reviewed by the Flutter IntelliJ team as described by [flutter/flutter-intellij/wiki/Triaging](https://github.com/flutter/flutter-intellij/wiki/Triaging).

Bugs relating to the website should be moved to the `flutter/website` repo.

#### Additional labels

Once the main labels above are added, consider what additional labels could be added, in particular:

Add any of the applicable "c: *" labels; typically only one will apply but sometimes `c: regression` will apply in conjunction with one of the others.

Add any of the applicable "a: *" labels. There are many, it's worth browsing the list to get an idea of which ones might apply.

### Issues requiring domain expertise

Sometimes it's not clear what the appropriate labels are for an issue, or you suspect it may be a duplicate but you lack enough domain knowledge to know for sure. If you know someone who has the expertise to triage the issue, you can assign the issue to them and add the label [assigned for triage](https://github.com/flutter/flutter/labels/assigned%20for%20triage), so the person knows that they are not expected to fix it, but to triage it.

### Additional comments

If you have something to say regarding the bug, for example if you happen to notice what the problem is, or if you have some insight based on having seen many other bugs over time, feel free to add a comment to that effect. Your experience is valuable and may help both the reporter and the rest of the Flutter team.


# Critical triage

On a weekly basis, we go through the following lists:

* [P0](https://github.com/flutter/flutter/issues?q=is%3Aopen+label%3AP0+sort%3Aupdated-asc): all bugs should be assigned, and progress should be happening actively. There should be an update within the last week. If no progress is happening and owner cannot work on it immediately (e.g. they're on vacation, they're busy with their day job, family reasons, etc), find a new owner.
* [Bugs flagged for additional triage](https://github.com/flutter/flutter/issues?q=is%3Aopen+label%3A%22will+need+additional+triage%22+sort%3Aupdated-asc): figure out what should be done with the bug, then remove the `will need additional triage` label.
* [The stale PRs](https://github.com/pulls?q=is%3Aopen+is%3Apr+archived%3Afalse+user%3Aflutter+sort%3Aupdated-asc+-label%3Abacklog): examine the 25 least-recently updated PRs, if the least recently updated one was updated more than 2 months ago. Until early 2022, this ignores PRs with the `backlog` label, to allow teams time to catch up.


# Area-focused triage

We intend for each area of the product to go through the following triage regularly:

* Look at open PRs and review them.
* Look at open bugs and determine what needs to be worked on.

It is recommended to do these in separate dedicated meetings. For teams with multiple areas of focus (e.g. design languages), it's recommended that each area of focus have its own meeting.

Within each meeting, the links below provide the order in which issues should be looked at, to best align with the team's unique needs.

Teams can use a variety of tools to prioritize bugs.

* Teams should use the priority labels `P0`...`P3`.
* Another tool is the [Projects](https://github.com/flutter/flutter/projects) page on GitHub. Feel free to create new projects as desired, and use it as you see fit.
* If you like using milestones, we can create new milestones. Contact @Hixie if that's interesting to you.
* The priority labels assigned to an issue indicate that the issue has been triaged by the relevant team.

## Engine

## Issue Triage

> :warning: This triage happens on Mondays. The contents here are mirrored from the Google-internal document [go/flutter-engine-triage-playbook](http://go/flutter-engine-triage-playbook) and may be stale. Do **NOT** make changes to the instructions here as they will be overwritten. :warning:

### Agenda

* All issues in severity class [P0](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aengine+-label%3Aplatform-web+label%3AP0++-label%3A%22a%3A+desktop%22+) need weekly review.
* Fix priorities of **_regressions_** found in releases still in the cherrypick window.
* Assign priorities to unprioritized issues that have been [tagged as regressions](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aengine+-label%3Aplatform-web+-label%3AP0+-label%3AP1+-label%3AP2+-label%3AP3+label%3A%22c%3A+regression%22++-label%3A%22a%3A+desktop%22+).
* Assign priorities to unprioritized issues that have been [tagged as flakes](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aengine+-label%3Aplatform-web+-label%3AP0+-label%3AP1+-label%3AP2+-label%3AP3+label%3A%22team%3A+flakes%22+-label%3A%22a%3A+desktop%22+).
* Assign priorities to unprioritized issues that have been [tagged as fatal crashes](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aengine+-label%3Aplatform-web+-label%3AP0+-label%3AP1+-label%3AP2+-label%3AP3+label%3A%22c%3A+fatal+crash%22+-label%3A%22a%3A+desktop%22+) and [crashes](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aengine+-label%3Aplatform-web+-label%3AP0+-label%3AP1+-label%3AP2+-label%3AP3++label%3A%22c%3A+crash%22+-label%3A%22a%3A+desktop%22+).
* Assign priorities to unprioritized issues that have been [tagged as performance issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aengine+-label%3Aplatform-web+-label%3AP0+-label%3AP1+-label%3AP2+-label%3AP3+label%3A%22c%3A+performance%22+-label%3A%22a%3A+desktop%22+).
* Catch [unprioritized issues not caught by other dragnets](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aengine+-label%3A%22in+triage%22+-label%3A%22waiting+for+customer+response%22+-label%3AP0+-label%3AP1+-label%3AP2+-label%3AP3+-label%3Aplatform-web+sort%3Acreated-asc+-label%3A%22a%3A+desktop%22+) to assign priorities.
* Shed a tear for all the other issues.
* Pitch your favorite issues.

### Issue Quality Checklist

* Correct labels.
* If you had to remove the engine label, stop and move on to the next issue.
* If you had to remove a label that makes the bug no longer qualify for triage, stop and move onto the next issue.
    * For example, if you were looking for unprioritized regressions but the issue is not a regression, remove the label and move on.
* Hide low quality comments.
* If an assignee is not necessary or cannot be found, find someone on the team that can be CC-ed if you think it’s necessary. CC folks sparingly. If you CC folks too much they will understandably stop responding. Don’t CC the same person more than a few times per triage run.

### Tips

* Restrict time spent on each issue. You don’t have to fix the issue!
    * 30 seconds for P0 and 10~15 seconds for the others seems to work.
* If the triage process cannot be completed within the allotted time, the process has failed. Perform items that could not be completed offline. Seek help.

## Pull Request Triage

> :warning: This triage happens on Thursdays. The contents here are mirrored from the Google-internal [go/flutter-engine-pr-triage-playbook](http://go/flutter-engine-pr-triage-playbook) and may be stale. Do **NOT** make changes to the instructions here as they will be overwritten. :warning:

### Objective

Make sure Flutter Engine Pull-Requests on GitHub are getting adequate attention, especially ones from external (non-Googler) contributors.

### Agenda

*   After completing each step, fill out the relevant entry [in the worksheet](http://go/flutter-engine-pull-request-triage-progress) so progress can be tracked.
*   Take a look at (the relatively few) [buildroot pull requests](https://github.com/flutter/buildroot/pulls).
*   Attempt landing [all pull requests that have been approved](https://github.com/flutter/engine/pulls?q=is%3Aopen+is%3Apr+draft%3Afalse+-label%3A%22Work+in+progress+%28WIP%29%22+review%3Aapproved+NOT+%22Roll+Skia%22+-label%3Aplatform-web+sort%3Acreated-asc).
    *   Ensure all presubmits pass.
        *   If there is a presubmit flake, [file a report](http://go/flutter-engine-presubmit-flake) and re-run presubmits.
    *   Ensure there are no conflicts.
        *   If there are conflicts, ask the author to rebase.
        *   If a previous request to rebase has not been addressed, close the PR as stale.
    *   If the author is a Googler, ping them with a request to land it.
    *   If the author is a non-Googler, add the “waiting for tree to go green” tag for the bot to land the PR.
*   Address [un-approved non-draft pull requests](https://github.com/flutter/engine/pulls?q=is%3Aopen+is%3Apr+draft%3Afalse+-label%3A%22Work+in+progress+%28WIP%29%22+-label%3A%22waiting+for+tree+to+go+green%22+-label%3A%22platform-web%22+-review%3Aapproved+-label%3A%22waiting+for+customer+response%22+NOT+%22Roll+Skia%22+NOT+%22Roll+Dart%22+NOT+%22Roll+Fuchsia%22+sort%3Aupdated-asc++-label%3A%22platform-web%22+) that have been least recently updated.
    *   If the PR is related to the web engine, add the platform-web tag and move on.
    *   If the author has indicated that the PR is a work in progress, add the “work in progress” tag and move on. Do **not** mark the PR as a draft as that will disable presubmits.
    *   If a reviewer has requested changes that havent been addressed, ping the author for an update.
        *   If a preview ping for an update has not been addressed, close the PR as stale.
    *   If a reviewer has requested changes that have been addressed, ping the reviewer for an approval.
    *   If there are no reviewers, assign a reviewer familiar with the relevant subsystem.
*   Address [draft pull-requests that have been least recently updated](https://github.com/flutter/engine/pulls?q=is%3Aopen+is%3Apr+label%3A%22Work+in+progress+%28WIP%29%22+-label%3A%22waiting+for+tree+to+go+green%22+-label%3A%22platform-web%22+-review%3Aapproved+-label%3A%22waiting+for+customer+response%22+NOT+%22Roll+Skia%22+sort%3Aupdated-asc++-label%3A%22platform-web%22+).
    *   If the pull request has no recent updates, ping the author if any progress is likely.
        *   If a previous ping was unanswered, close the PR as stale.

## Design languages

### Material Design

* [Material Design PRs](https://github.com/flutter/flutter/pulls?q=is%3Aopen+is%3Apr+label%3A%22f%3A+material+design%22+sort%3Aupdated-asc)
* [P0 bugs](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22f%3A+material+design%22+sort%3Aupdated-asc+label%3A%22P0%22)
* [Flakes](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22f%3A+material+design%22+sort%3Aupdated-asc+label%3A%22team%3A+flakes%22)
* [Regressions](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22f%3A+material+design%22+sort%3Aupdated-asc+label%3A%22c%3A+regression%22)
* [Crash bugs](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22f%3A+material+design%22+sort%3Aupdated-asc+label%3A%22c%3A+crash%22)
* Consider issues with the [annoyance](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22f%3A+material+design%22+label%3A%22a%3A+annoyance%22+sort%3Aupdated-asc) and [quality](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22f%3A+material+design%22+label%3A%22a%3A+quality%22+sort%3Aupdated-asc) labels
* [Popular issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22f%3A+material+design%22+sort%3Areactions-%2B1-desc+-label%3A%22c%3A+new+feature%22) (look at the top 10ish)
* Glance at the [Recent issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22f%3A+material+design%22+sort%3Acreated-desc) (to see if any unexpected trends show up)
* If you get this far, triage [all the other Material issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22f%3A+material+design%22+sort%3Aupdated-asc)
<!--
* [Popular feature requests](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22f%3A+material+design%22+sort%3Areactions-%2B1-desc+label%3A%22c%3A+new+feature%22) (look at the top 10ish)
-->

If you come across a bug that is unrelated to material design, remove the `f: material design` label and leave a comment explaining why. That will send it to the framework triage process.

### Cupertino (also covered under iOS)

* [Cupertino P0](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22P0%22+label%3A"f%3A+cupertino")

## Core Framework 
(excluding Material Design, Cupertino, Desktop, and Web-specific issues)

If you come across a bug that is unrelated to the framework, remove the `framework` label and leave a comment explaining why. That will send it back to triage.

* [P0 bugs](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aframework+-label%3A%22f%3A+material+design%22+-label%3A%22f%3A+cupertino%22+-label%3Aplatform-web+sort%3Aupdated-asc+label%3A%22P0%22)
* [Framework PRs](https://github.com/flutter/flutter/pulls?q=is%3Aopen+is%3Apr+label%3Aframework+-label%3A%22f%3A+material+design%22+-label%3A%22f%3A+cupertino%22+sort%3Aupdated-asc+)
* [Flakes](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aframework+-label%3A%22f%3A+material+design%22+-label%3A%22f%3A+cupertino%22+-label%3Aplatform-web+sort%3Aupdated-asc+label%3A%22team%3A+flakes%22)
* [Regressions](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aframework+-label%3A%22f%3A+material+design%22+-label%3A%22f%3A+cupertino%22+-label%3Aplatform-web+sort%3Aupdated-asc+label%3A%22c%3A+regression%22)
* [Crash bugs](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aframework+-label%3A%22f%3A+material+design%22+-label%3A%22f%3A+cupertino%22+-label%3Aplatform-web+sort%3Aupdated-asc+label%3A%22c%3A+crash%22)
* [Incoming issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aframework+-label%3A%22f%3A+material+design%22+-label%3A%22f%3A+cupertino%22+-label%3Aplatform-web+sort%3Acreated-desc+-label%3AP0+-label%3AP1+-label%3AP2+-label%3AP3+-label%3A%22a%3A+desktop%22+) - assign priorities (look at two pages, stop earlier if time runs out)

<details>
<summary>Open All PRs or Issues on a GitHub Page</summary>

```js
// This script is intended to be run in chrome devtools console
// during triage to open PRs and Issues faster.

// Before the script can be run you need to enable popups in Chrome
// 1. On your computer, open Chrome Chrome.
// 2. At the top right, click More More and then Settings.
// 3. Click Privacy and security and then Site Settings.
// 4. Click Pop-ups and redirects.
// 5. Choose the option you want as your default setting.
//
// https://support.google.com/chrome/answer/95472?hl=en&co=GENIE.Platform%3DDesktop

const plural = window.location.toString().split('?')[0];
const singular = plural.substring(0, plural.length-1);
const suffix = singular.includes("issue") ? "s" : "";
const re = new RegExp("^" + singular + suffix + "/\\d+$");

var urls = document.getElementsByTagName('a');

var targets = []
for (url in urls) {
    var link = urls[url].href;
    if(link == undefined) continue;
    if(link.match(re) == null) continue;
    if(targets.includes(link)) continue;
    targets.push(link);
}

targets.forEach((target) => window.open(target));
```

</details>


If time allows:
* [Popular bugs](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aframework+-label%3A%22f%3A+material+design%22+-label%3A%22f%3A+cupertino%22+-label%3Aplatform-web+sort%3Areactions-%2B1-desc+-label%3A%22c%3A+new+feature%22+-label%3A%22c%3A+new+feature%22) (look at the top 10ish)
* [Popular feature requests](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aframework+-label%3A%22f%3A+material+design%22+-label%3A%22f%3A+cupertino%22+-label%3Aplatform-web+sort%3Areactions-%2B1-desc+label%3A%22c%3A+new+feature%22) (look at the top 10ish)

## Tool

Flutter CLI tool issue triage happens weekly. In order, triage open issues with the label:

- [P0](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Atool+label%3Ap0)
- [reproducible issues](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Atool++sort%3Acreated-desc+label%3A%22has+reproducible+steps%22++-label%3AP0+-label%3AP1+-label%3AP2+-label%3AP3)
- [P1](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Atool+label%3Ap1)
- [Popular issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Atool+sort%3Areactions-%2B1-desc+-label%3A%22c%3A+new+feature%22+-label%3A%22c%3A+new+feature%22) (look at the top 10ish)
- [Popular feature requests](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Atool+sort%3Areactions-%2B1-desc+label%3A%22c%3A+new+feature%22) (look at the top 10ish)
- [unprioritized issues](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Atool+-label%3A%22has+reproducible+steps%22+sort%3Acreated-desc+-label%3AP0+-label%3AP1+-label%3AP2+-label%3AP3+)

For each group of issues:

- If an issue is completely unrelated to any tool code (for example, is a bug upstream in pub) find or file an upstream issue, link to that issue on the Flutter issue.
- If the issue belongs to another domain (for example platform-web or platform-dart) ensure it has the correct label
- Ensure it is assigned (if it is P3 or higher)
- If the issue has not been updated [within a week](https://github.com/flutter/flutter/wiki/Issue-hygiene), ask the assignee on the issue for an update.
- If the issue is blocked by something else, ensure that an issue is filed and an appropriate owner is aware of the blocker.

PR review also happens weekly. The query used is https://github.com/flutter/flutter/pulls?q=is%3Aopen+is%3Apr+label%3Atool+sort%3Aupdated-asc+-is%3Adraft (open PRs with the `tool` label that are not marked drafts). For each PR, the team will ensure (in order):

- There is a linked tracking issue (some trivial changes may not need tracking issues)
- its author has signed the CLA
- CI tests are passing
- any changed behavior is tested
- a reviewer is assigned

PRs with the `waiting customer response` label for more than 3 weeks are closed with a message that they are welcome to re-open and address feedback.

## Web

* Open the [Primary Triage Link](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aplatform-web+-label%3A%22waiting+for+customer+response%22+-label%3A%22waiting+for+PR+to+land+%28fixed%29%22+-label%3Atool+-label%3A%22assigned+for+triage%22+-label%3A%22dependency%3A+dart%22+-label%3AP0+-label%3AP1+-label%3AP2+-label%3AP3+no%3Aassignee) then for each issue take one of the following actions:
  * Add a P2 priority label to indicate the issue is important but not one we can work on soon.
  * Add a P3 priority label to indicate the issue is not one we believe is important at this time.
  * Redirect it to another team (either by relabeling it, or by adding one of the `dependency: *` labels).
  * Deduplicate it with another issue.
  * Close it, with an explanation of why it will not be fixed (e.g., already fixed, invalid, not actionable).
  * Assign it to someone who has the bandwidth to work on it in the coming month, and mark it a P0 or P1 to indicate "we're actively working on it" (avoid P2 and P3 because these signal "we may work on these in the future" rather than now).
  * Assign to someone and add the `assigned for triage` label. The assignee is expected to perform one of the above after the current meeting but before the next meeting.
* Find a reviewer for open [web PRs](https://github.com/pulls?q=is%3Aopen+is%3Apr+archived%3Afalse+user%3Aflutter+sort%3Aupdated-asc+label%3Aplatform-web)
* Review all "stop everything you're doing and fix this" issues and do your best to find an owner: [P0 issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22platform-web%22+sort%3Aupdated-asc+label%3A%22P0%22)
* [Flakes](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A"platform-web"+sort%3Aupdated-asc+label%3A%22team%3A+flakes%22)
* [Regressions](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A"platform-web"+sort%3Aupdated-asc+label%3A%22c%3A+regression%22)
* [Crash bugs](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A"platform-web"+sort%3Aupdated-asc+label%3A%22c%3A+crash%22)
* Glance at the [Recent issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A"platform-web"+sort%3Acreated-desc) (to see if any unexpected trends show up)
* Consider issues with the [annoyance](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A"platform-web"+label%3A%22a%3A+annoyance%22+sort%3Aupdated-asc) and [quality](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A"platform-web"+label%3A%22a%3A+quality%22+sort%3Aupdated-asc) labels
* [Popular issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A"platform-web"+sort%3Areactions-%2B1-desc+-label%3A%22c%3A+new+feature%22+-label%3A%22c%3A+new+feature%22) (look at the top 10ish)
* [Popular feature requests](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A"platform-web"+sort%3Areactions-%2B1-desc+label%3A%22c%3A+new+feature%22) (look at the top 10ish)
* If you get this far, triage [all the other Web issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A"platform-web"+sort%3Aupdated-asc)

If you come across a bug that is unrelated to the Web backend, remove the `platform-web` label and leave a comment explaining why. That will send it back to triage.

Web issue triage is covered by two meetings. Urgent P0-P2 issues discussed at the team weekly. Everything else at a dedicated triage meeting. To reduce the amount of time people spend in meetings two optimizations are used:

* Issues labeled with `a: debugging` are looked at prior to the triage meeting and if that queue is empty the Dart team is notified so they don't need to attend.
* Frequently some team members volunteer to triage issues outside the triage meeting. If there are no issues in the queue the meeting is canceled.

## Android

* [P0 bugs](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aplatform-android+sort%3Aupdated-asc+label%3A%22P0%22)
* [Issues without priorities](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22platform-android%22+-label%3AP0+-label%3AP1+-label%3AP2+-label%3AP3+-label%3Aframework) (excluding framework issues)
* PRs: [Engine](https://github.com/flutter/engine/pulls?q=is%3Aopen+draft%3Afalse+is%3Apr+label%3Aplatform-android+-label%3A%22Work+in+progress+%28WIP%29%22+sort%3Aupdated-asc), [Framework/Tool](https://github.com/flutter/flutter/pulls?q=is%3Aopen+draft%3Afalse+is%3Apr+label%3Aplatform-android+label%3Atool+-label%3A%22work+in+progress%3B+do+not+review%22+sort%3Aupdated-asc), [Plugins \(non-dependabot\)](https://github.com/flutter/packages/pulls?q=is%3Aopen+draft%3Afalse+is%3Apr+label%3Aplatform-android+sort%3Aupdated-asc+-author%3Aapp%2Fdependabot+), [Plugins \(dependabot\)](https://github.com/flutter/packages/pulls?q=is%3Aopen+draft%3Afalse+is%3Apr+label%3Aplatform-android+sort%3Aupdated-asc+author%3Aapp%2Fdependabot+)
* [Flakes](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aplatform-android+sort%3Aupdated-asc+label%3A%22team%3A+flakes%22)
* [Regressions](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aplatform-android+sort%3Aupdated-asc+label%3A%22c%3A+regression%22)
* [Crash bugs](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aplatform-android+sort%3Aupdated-asc+label%3A%22c%3A+crash%22), especially [fatal crashes](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aplatform-android+sort%3Aupdated-asc+label%3A%22c%3A+crash%22+label%3A%22c%3A+fatal+crash%22)
* Consider issues with the [annoyance](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aplatform-android+label%3A%22a%3A+annoyance%22+sort%3Aupdated-asc) and [quality](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aplatform-android+label%3A%22a%3A+quality%22+sort%3Aupdated-asc) labels
* [Popular issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aplatform-android+sort%3Areactions-%2B1-desc+-label%3A%22c%3A+new+feature%22+-label%3A%22c%3A+new+feature%22) (look at the top 10ish)
* Glance at the [Recent issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aplatform-android+sort%3Acreated-desc) (to see if any unexpected trends show up)
* [Popular feature requests](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aplatform-android+sort%3Areactions-%2B1-desc+label%3A%22c%3A+new+feature%22) (look at the top 10ish)
* [Issues with the website/codelabs](https://github.com/flutter/website/issues?q=is%3Aissue+is%3Aopen+label%3A%22tarp%3Aandroid%22)
* If you get this far, triage [all the other Android issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Aplatform-android+sort%3Aupdated-asc)

## iOS

iOS issues are triaged when the `platform-ios` label is applied.

* Add or remove labels as needed.
* Deduplicate with open issues.
* If it is high priority, make it a P0 or P1 and add an assignee, or comment and direct to the appropriate
team to request it be prioritized.

P2 and P3 priority labels are not added as a part of iOS triage.  Most iOS issues are triaged by other teams
(tool, engine, framework, or ecosystem teams).

Apple's https://developer.apple.com/news is periodically checked for updates that might affect us.

PRs are reviewed weekly across the framework, packages, and engine repositories.

* [iOS Framework PRs](https://github.com/flutter/flutter/pulls?q=is%3Aopen+is%3Apr+label%3Aplatform-ios+sort%3Acreated-asc+-is%3Adraft)
* [iOS Plugins PRs](https://github.com/flutter/packages/pulls?q=is%3Aopen+is%3Apr+label%3Aplatform-ios+sort%3Acreated-asc+-is%3Adraft)
* [iOS Engine PRs](https://github.com/flutter/engine/pulls?q=is%3Aopen+is%3Apr+label%3Aplatform-ios+sort%3Acreated-asc+-is%3Adraft)

For each PR, the team ensures:

* Reviewers have been assigned.
* The issue has been updated by a reviewer or the author within the last week. If not, comment to
tag the person the PR is waiting on to remind them to update or review the PR.
* If not already addressed, add comments about failing CI tests and suggestions for how to fix them.

### Cupertino (also covered under Design Languages)

* [Cupertino P0](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22P0%22+label%3A"f%3A+cupertino")

## Ecosystem

* Critical issues: [P0](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-ecosystem+label%3AP0+sort%3Aupdated-asc)
* [Untriaged issues](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-ecosystem%2Cfyi-ecosystem+-label%3Atriaged-ecosystem+no%3Aassignee+-label%3A%22will+need+additional+triage%22+sort%3Aupdated-asc)
* [PRs](https://github.com/flutter/packages/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-asc)
* Skim recent non-ecosystem [`a: plugins`](https://github.com/flutter/flutter/issues?q=is%3Aopen+label%3A%22a%3A+plugins%22+-label%3Ateam-ecosystem+-label%3Atriaged-ecosystem) and [`packages`](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Apackage+-label%3Ateam-ecosystem+-label%3Atriaged-ecosystem+sort%3Acreated-desc+) issues.
    * These fall under another team's triage, but are things the ecosystem team might want to be aware of.
* Check on important categories of bugs for anything that needs follow-up:
    * [Flakes](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Apackage%2Cplugin+sort%3Aupdated-asc+label%3A%22c%3A+flake%22%2C%22team%3A+flakes%22+)
    * [Regressions](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Ateam-ecosystem+sort%3Aupdated-asc+label%3A%22c%3A+regression%22+) (and [non-ecosystem package regressions](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+-label%3Ateam-ecosystem+label%3Apackage%2Cplugin+sort%3Aupdated-asc+label%3A%22c%3A+regression%22+))
    * [Package crash bugs](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Apackage,plugin+sort%3Aupdated-asc+label%3A%22c%3A+crash%22)
    * [Popular issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Ateam-ecosystem+sort%3Areactions-%2B1-desc) (look at the top 10ish)
* If you get this far, look at [the stalest issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Ateam-ecosystem+sort%3Aupdated-asc+) to see if they need updates (such as closing obsolete bugs).

## Desktop

* [Desktop PRs on the engine](https://github.com/flutter/engine/pulls?q=is%3Aopen+is%3Apr+label%3A%22affects%3A+desktop%22+sort%3Aupdated-asc)
* [Desktop PRs on the framework](https://github.com/flutter/flutter/pulls?q=is%3Aopen+is%3Apr+label%3A%22a%3A+desktop%22+sort%3Aupdated-asc)
* [Bugs without priorities](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22a%3A+desktop%22+-label%3AP0+-label%3AP1+-label%3AP2+-label%3AP3)
* [P0 bugs](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22a%3A+desktop%22+sort%3Aupdated-asc+label%3A%22P0%22)
* [Flakes](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22a%3A+desktop%22+sort%3Aupdated-asc+label%3A%22team%3A+flakes%22)
* [Regressions](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22a%3A+desktop%22+sort%3Aupdated-asc+label%3A%22c%3A+regression%22)
* [Crash bugs](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22a%3A+desktop%22+sort%3Aupdated-asc+label%3A%22c%3A+crash%22), especially [fatal crashes](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22a%3A+desktop%22+sort%3Aupdated-asc+label%3A%22c%3A+crash%22+label%3A%22c%3A+fatal+crash%22)
* Consider issues with the [annoyance](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22a%3A+desktop%22+label%3A%22a%3A+annoyance%22+sort%3Aupdated-asc) and [quality](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22a%3A+desktop%22+label%3A%22a%3A+quality%22+sort%3Aupdated-asc) labels
* Glance at the [Recent issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22a%3A+desktop%22+sort%3Acreated-desc) (to see if any unexpected trends show up)
* [Popular issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22a%3A+desktop%22+sort%3Areactions-%2B1-desc+-label%3A%22c%3A+new+feature%22+-label%3A%22c%3A+new+feature%22) (look at the top 10ish)
* [Popular feature requests](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22a%3A+desktop%22+sort%3Areactions-%2B1-desc+label%3A%22c%3A+new+feature%22) (look at the top 10ish)
* If you get this far, triage [all the other desktop issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22a%3A+desktop%22+sort%3Aupdated-asc)

If you come across a bug that is unrelated to desktop app development, remove the `a: desktop` label and leave a comment explaining why. That will send it back to triage.

## Infrastructure

* [P0 issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22team%3A+infra%22+sort%3Aupdated-asc+-label%3A%22passed+secondary+triage%22+label%3A%22P0%22)
* [Flakes](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22team%3A+infra%22+sort%3Aupdated-asc+label%3A%22team%3A+flakes%22+-label%3A%22passed+secondary+triage%22)
* [Regressions](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22team%3A+infra%22+sort%3Aupdated-asc+label%3A%22c%3A+regression%22+-label%3A%22passed+secondary+triage%22)
* [Crash bugs](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22team%3A+infra%22+sort%3Aupdated-asc+label%3A%22c%3A+crash%22+-label%3A%22passed+secondary+triage%22)
* [Postmortems action items](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22team%3A+infra%22+sort%3Aupdated-asc+label%3A%22postmortem%22+)
* [Review open flutter/cocoon pull requests](https://github.com/flutter/cocoon/pulls)
* [Review open infra gob CLs](https://flutter-review.googlesource.com/q/status:open+-is:wip+)
* [Popular issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22team%3A+infra%22+sort%3Areactions-%2B1-desc+-label%3A%22c%3A+new+feature%22+-label%3A%22c%3A+new+feature%22+-label%3A%22passed+secondary+triage%22) (look at the top 10ish)
* [Popular feature requests](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22team%3A+infra%22+sort%3Areactions-%2B1-desc+label%3A%22c%3A+new+feature%22+-label%3A%22passed+secondary+triage%22) (look at the top 10ish)
* If you get this far, triage [all the other infrastructure issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22team%3A+infra%22+-label%3A%22passed+secondary+triage%22+sort%3Aupdated-asc)
* Assign a priority to [the unprioritized issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3A%22team%3A+infra%22+-label%3AP0+-label%3AP1+-label%3AP2+-label%3AP3+sort%3Aupdated+)

If you come across a bug that is unrelated to the testing infrastructure, remove the `team: infra` label and leave a comment explaining why. That will send it back to triage.

## Go Router and Go Router Builder

* [Go router project](https://github.com/orgs/flutter/projects/17)
* [Untriaged Go router issue](https://github.com/flutter/flutter/issues?q=is%3Aopen+label%3A%22p%3A+go_router%22+-project%3Aflutter%2F17)
* [Untriaged Go router builder issue](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+-project%3Aflutter%2F17+label%3A%22p%3A+go_router_builder%22)
* [Package PRs](https://github.com/flutter/packages/pulls?q=is%3Apr+is%3Aopen+label%3A%22p%3A+go_router%22%2C%22p%3A+go_router_builder%22+)

## News Toolkit
The Flutter News Toolkit (flutter.dev/news)is an application template for news and content application. It contains pre-built modules such as user onboarding, push notifications, content feeds/pages, ads integration, subscription, search, etc. Developers can use these pre-built modules out of the box, or modify/swap any components as needed. The Flutter News Toolkit aims to significantly reduce the amount of development time required to build a news or content application. 

Issues related to the Flutter News Toolkit are triaged when the `news_toolkit` label is applied. Area PM and Google professional services team will triage all labeled issues on a weekly basis. 

If it is high priority, make it a P0-P3, or comment and direct to the appropriate team to request it be prioritized.
If you come across a bug that is unrelated to the Flutter News Toolkit, remove the `news_toolkit` label and leave a comment explaining why. That will send it back to triage.

* [All Flutter News Toolkit issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Anews_toolkit+sort%3Aupdated-desc)
* [P0 issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Anews_toolkit+sort%3Aupdated-desc+label%3A%22P0%22)
* [P1 issues](https://github.com/flutter/flutter/issues?q=is%3Aopen+is%3Aissue+label%3Anews_toolkit+sort%3Aupdated-desc+label%3A%22P1%22)

## Release Eng

Google's release team triages issues on GitHub and Google-internal issues. The goal is to support Google-internal customers, give visibility to high priority bugs, and unblock members of the team. For issues with Flutter releases or LUCI infrastructure, file issues on
[Flutter's GitHub](https://github.com/flutter/flutter/issues/new) with the label "team: release".
* [blockers in better flutter releases](https://github.com/orgs/flutter/projects/29/views/4)
* [team: release bugs](https://github.com/orgs/flutter/projects/29/views/5)

## Google Testing

Google Testing is currently supported by the release eng team. Most issues on GitHub relating to Google Testing are "umbrella bugs" that point to several Google-internal bugs with specific action items.

* [team: google testing bugs](https://github.com/orgs/flutter/projects/29/views/5)

## Adding a new team

To add a new team:

1. Create a new section above, copying-and-pasting one of the existing sections, and update it accordingly.
2. Update all the parts of this wiki page that are labeled (in the source) with `<!--ALL-LABELS-->`.

# Primary issue triage process

The process of triaging new incoming bugs consists of processing the list of [issues without team-* labels, with no assignees, and not labeled `will need additional triage`](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+no%3Aassignee+-label%3A%22will+need+additional+triage%22+-label%3Ateam-release%2Cteam-codelabs%2Cteam-ecosystem%2Cteam-infra%2Cteam-engine%2Cteam-framework%2Cteam-news%2Cteam-ios%2Cteam-tool%2Cteam-web%2Cteam-desktop%2Cteam-design%2Cteam-android%2Cteam-google-testing%2Cteam-go_router+-label%3A%22team%3A+infra%22+) as described in this section, so as to make that list empty.


### General

To triage an issue, first look at the bug report, and try to understand what the described problem is. Edit the original comment to remove boilerplate that the bug reporter didn't remove. Edit the original comment to add backticks (\`\`\`) around blocks of stack traces, code, the output of shell scripts like `flutter doctor`, etc. Ensure that the title is a meaningful summary of the issue. These changes make the bug much easier to manage.

If their report is **unclear**, doesn't give sufficient steps to reproduce, or is otherwise lacking in sufficient detail for us to act on it, add a polite comment asking for additional information, add the `waiting for customer response` label, then skip the remaining steps.

If the bug is **still unclear** -- we have previously asked for more detail, and the bug reporter has had a chance to provide additional feedback, but has not been able to do so in a way that makes the bug actionable -- either apologize for us not being able to fix it and then close the bug, or add the `waiting for customer response` label, depending on your confidence that the reporter will be able to eventually provide sufficient detail. Then, skip the remaining steps. It is fine to be aggressive in closing bugs where the issue is not clear, because we have plenty of other issues where the bug _is_ clear and there's really no value to us in having low-quality bugs open in our bug database.

If the issue describes something that you know for a fact has been **fixed** since the bug report was filed, add a cheerful comment saying so, close the issue, and skip the remaining steps.

If the bug is **clear enough** for us to act on it, continue with the following steps. To reach this step, the bug should be actionable, with clear steps to reproduce the problem. We have enough bugs filed that we will not run out of work any time soon; therefore, it is reasonable to be quite aggressive in establishing if a bug is sufficiently clear.

#### Artifacts

Ideally every issue would have a sample app that demonstrated the problem.

Performance bugs should have timeline traces.

Crashes should have crash logs with a Flutter version so that the [flutter-symbolizer-bot](https://github.com/flutter-symbolizer-bot) can do its work (see also [[Crashes]]).

#### What makes an issue actionable

An _actionable_ issue is one for which it is easy to determine if a particular PR means the issue can be closed or not. Issues whose descriptions are vague, or that express a general malaise or general desire, issues that specify a failure mode but no steps to reproduce the problem, and other issues where the nature of the problem is not clear and where it would be difficult to determine if any particular change could actually fix the problem, should be closed.

One example of an unactionable issue is one with such vaguely described symptoms that lots of people claim to have the same problem even when their described situations differ in mutually exclusive ways.

As a project with literally thousands of open issues, we are not lacking in feedback. Time that would be spent trying to understand an unclear issue could be more effectively spent on a bug with a clear description. Unactionable bugs are simply not valuable enough to keep around when we have many actionable bugs already. Indeed, given how such issues are likely to affect search results, confuse new users filing issues, or attract hostile comments due to remaining open for a long time, they may literally have a negative value to the project.

#### Unactionable bugs with unusual symptoms

As discussed above, if a filed issue is unactionable due to vagueness or a lack of steps to reproduce, it should be closed, because we're never going to get to it if we don't know what the problem is given that we have many, _many_ other bugs that we _can_ make progress on today.

In the specific case of a bug with unclear steps to reproduce but very specific symptoms, we like to leave the issue open so that other people having the same problem can congregate together and maybe together we can figure out the underlying cause. This only applies to issues that have very specific symptoms like a specific and unusual crash signature, a specific and unusual error message, or other unusual and recognizable symptoms, and where some effort was made on the part of the bug reporter to determine the cause (even if that effort was ultimately futile).

### Duplicates

If you recognize that this bug is a duplicate of an existing bug, add a reference to that bug in a comment, then close the bug. Skip the remaining steps. As you triage more and more bugs you will become more and more familiar with the existing bugs and so you will get better and better at marking duplicates in this way.

When closing the duplicate bug, the github issue tracker does not copy the list of people being notified on the closed bug into the original bug. This can matter, especially when asking on the original bug for things like reproduction steps. Consider cc'ing the author of the duplicate issue into the original issue, especially if we're still trying to determine reproduction steps for the issue.

### Requests for help (documentation issues)

If the bug report is a question, then it probably belongs in Stack Overflow or on our #help channel or some other forum for getting help. However, if it appears that the reporter did try to read our documentation to find the answer, and failed, or, if you look in our documentation and find it is inadequate here, then please consider it a documentation bug (and update the summary accordingly). 

If you are confident our official documentation (on flutter.dev or api.flutter.dev) fully answers their question, then provide a link to the relevant page and close the issue, being very polite and asking them to reopen if the documentation is not sufficiently clear for them.

### Labels

**General rule: The more labels an issue has, the better!** _See also: [List of labels](https://github.com/flutter/flutter/labels)_

Some labels are used to track the flow of issues from the time they're filed until they're assigned to a specific team for execution. You should use these to track the state of an issue through your first-level triage process. These are:

  * `in triage`: You are presently looking at an issue and trying to determine what other labels you should give it.
  * `assigned for triage`: The issue is assigned to a domain expert for further triage.
  * `has reproducible steps`: The issue has a reproducible case or test, Flutter doctor output, and usable stack traces if appropriate. It is actionable in the sense that it can be routed to a domain team for action.
  * `needs repro info`: We need more reproduction steps in order to be able to act on this issue.
  * `workaround available`: A workaround is available to overcome the issue until it is properly addressed. Read more about [providing workarounds](https://github.com/flutter/flutter/wiki/Issue-hygiene#comments-providing-workarounds).
  * `will need additional triage`: Assign this if you don't know how to route it to a team.

**To complete the triage of an issue, add one (and only one) `team-*` label**. In general the flow chart for team assignment is as follows, stopping as soon as the first `team-` label is assigned:

- If it's about the flutter/news_toolkit repository, add `team-news`.
- If it's about a codelab, add `team-codelab`.
- If it's about the release process or tooling (e.g., `conductor`), add `team-release`.
- If it's about the Flutter team's CI or infrastructure:
  - If it's about the Google Testing CI check, add `team-google-testing`.
  - Otherwise, add `team-infra`.
- If it's specific to a single platform, add that platform (`team-android`, `team-desktop`, `team-ios`, or `team-web`).
- If it's about the Flutter engine, add `team-engine`.
- If it's about the Flutter framework:
  - If it's about Cupertino or Material Design, add `team-design`.
  - Otherwise, add `team-framework`.
- If it's about the Flutter tool, add `team-tool`.
- If it's about a first-party package:
  - If it's about `go_router` or `go_router_builder`, add `team-go_router`.
  - Otherwise, add `team-ecosystem`.
- If none of the above apply, add `will need additional triage`.

Bugs relating to the developer tools should be moved to the `flutter/devtools` repo, unless it looks like the first step is a change to the core parts of Flutter (in which case it should receive the `d: devtools` label as well as the pertinent labels for where the work should occur). Issues tagged with `d: devtools` or moved to the `flutter/devtools` repo will be triaged as described by [flutter/devtools/wiki/Triage](https://github.com/flutter/devtools/wiki/Triage).

Bugs relating to the IDEs should be moved to the `flutter/flutter-intellij` repo, unless it looks like the first step is a change to the core parts of Flutter (in which case it should receive the `d: intellij` label as well as the pertinent labels for where the work should occur).
Issues tagged with `d: intellij` will be reviewed by the Flutter IntelliJ team as described by [flutter/flutter-intellij/wiki/Triaging](https://github.com/flutter/flutter-intellij/wiki/Triaging).

Bugs relating to the website should be moved to the `flutter/website` repo.

#### Additional labels

Once the main labels above are added, consider what additional labels could be added, in particular:

Add any of the applicable "c: *" labels; typically only one will apply but sometimes `c: regression` will apply in conjunction with one of the others.

Add any of the applicable "a: *" labels. There are many, it's worth browsing the list to get an idea of which ones might apply.

### Additional comments

If you have something to say regarding the bug, for example if you happen to notice what the problem is, or if you have some insight based on having seen many other bugs over time, feel free to add a comment to that effect. Your experience is valuable and may help both the reporter and the rest of the Flutter team.

# Triage process for teams

We intend for each area of the product to go through the following triage regularly:

* Look at open bugs and determine what needs to be worked on.
* Look at open PRs and review them.

It is recommended to do these in separate dedicated meetings. For teams with multiple areas of focus (e.g. design languages), it's recommended that each area of focus have its own meeting.

## Team issue triage process

Each team has a label, for example `team-engine` is the engine team's label. Each issue gets assigned to a team during primary triage. In addition, each team has a "triaged" label (e.g. `triaged-engine`) and an "FYI" label (e.g. `fyi-engine`).

Each team has an **incoming issue list**, the issues assigned to that team (team-foo), or marked for the attention of that team (fyi-foo), that the team has not yet triaged (triaged-foo). See below for links to those issue lists for each team.

Each issue in this list should be examined, cleaned up (see next section), and either:
- closed, with a comment saying why (e.g. is a duplicate, is not actionable, is invalid). The [`r:`](https://github.com/flutter/flutter/labels?q=r%3A) labels may be of use when closing an issue.
- given a [priority](https://github.com/flutter/flutter/wiki/Issue-hygiene#priorities), and tagged with the team's corresponding `triaged-*` label. This marks the issue as triaged.
- sent to another team, by removing the current `team-*` label and adding another one. A comment should be added explaining the action.
- sent back to primary triage, by removing the `team-*` label but not adding another one. A comment should be added explaining the action.
- escalated to critical triage, by adding the `will need additional triage` label. A comment should be added explaining the action.

In addition, each team should look at their **P0 list**, and ensure that progress is being made on each one. Every P0 issue should have an update posted at least once a week.

Teams may also look at other lists (e.g. checking over previously-triaged regression issues, checking all P1 issues, checking assigned issues, etc), as appropriate.

To flag an issue for attention by another team, the `fyi-*` label for that team can be set on the label. This does not assign the issue to that team, it just adds it to their triage queue.

### Checklist for cleaning up issues

When looking at an issue, perform the following cleanup steps:

* Correct any typos and inaccuracies in the summary.
* Correct the set of labels applied.
* Hide low quality comments.

Restrict the time you spend on each issue during triage. You don’t have to fix the issue! 30 seconds for P0 and 10~15 seconds for the others seems is reasonable!

<details>
<summary>JS script to apen all PRs or issues on a GitHub page</summary>

```js
// This script is intended to be run in chrome devtools console
// during triage to open PRs and Issues faster.

// Before the script can be run you need to enable popups in Chrome
// 1. On your computer, open Chrome Chrome.
// 2. At the top right, click More More and then Settings.
// 3. Click Privacy and security and then Site Settings.
// 4. Click Pop-ups and redirects.
// 5. Choose the option you want as your default setting.
//
// https://support.google.com/chrome/answer/95472?hl=en&co=GENIE.Platform%3DDesktop

const plural = window.location.toString().split('?')[0];
const singular = plural.substring(0, plural.length-1);
const suffix = singular.includes("issue") ? "s" : "";
const re = new RegExp("^" + singular + suffix + "/\\d+$");

var urls = document.getElementsByTagName('a');

var targets = []
for (url in urls) {
    var link = urls[url].href;
    if(link == undefined) continue;
    if(link.match(re) == null) continue;
    if(targets.includes(link)) continue;
    targets.push(link);
}

targets.forEach((target) => window.open(target));
```

</details>

## PR triage process

Teams should also go through all PRs in their area (ideally in a separate meeting). PRs can apply to multiple areas, and different teams have different methods of organizing code, so there is no uniform guidance for this process.

## Links for teams

### Android platform team (`team-android`)

- [Incoming issue list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-android%2Cfyi-android+-label%3Atriaged-android+no%3Aassignee+-label%3A%22will+need+additional+triage%22+sort%3Aupdated-asc)
- [P0 list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-android+label%3AP0+sort%3Aupdated-asc)
- PRs: [Engine](https://github.com/flutter/engine/pulls?q=is%3Aopen+draft%3Afalse+is%3Apr+label%3Aplatform-android+-label%3A%22Work+in+progress+%28WIP%29%22+sort%3Aupdated-asc), [Framework/Tool](https://github.com/flutter/flutter/pulls?q=is%3Aopen+draft%3Afalse+is%3Apr+label%3Aplatform-android+label%3Atool+-label%3A%22work+in+progress%3B+do+not+review%22+sort%3Aupdated-asc), [Plugins \(non-dependabot\)](https://github.com/flutter/packages/pulls?q=is%3Aopen+draft%3Afalse+is%3Apr+label%3Aplatform-android+sort%3Aupdated-asc+-author%3Aapp%2Fdependabot+), [Plugins \(dependabot\)](https://github.com/flutter/packages/pulls?q=is%3Aopen+draft%3Afalse+is%3Apr+label%3Aplatform-android+sort%3Aupdated-asc+author%3Aapp%2Fdependabot+)

### Codelabs team (`team-codelabs`)

- [Incoming issue list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-codelabs%2Cfyi-codelabs+-label%3Atriaged-codelabs+no%3Aassignee+-label%3A%22will+need+additional+triage%22+sort%3Aupdated-asc)
- [P0 list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-codelabs+label%3AP0+sort%3Aupdated-asc)

### Design Languages team (`team-design`)

- [Incoming issue list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-design%2Cfyi-design+-label%3Atriaged-design+no%3Aassignee+-label%3A%22will+need+additional+triage%22+sort%3Aupdated-asc)
- [P0 list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-design+label%3AP0+sort%3Aupdated-asc)
- [Material Design PRs](https://github.com/flutter/flutter/pulls?q=is%3Aopen+is%3Apr+label%3A%22f%3A+material+design%22+sort%3Aupdated-asc)

### Desktop platforms team (`team-desktop`)

- [Incoming issue list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-desktop%2Cfyi-desktop+-label%3Atriaged-desktop+no%3Aassignee+-label%3A%22will+need+additional+triage%22+sort%3Aupdated-asc)
- [P0 list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-desktop+label%3AP0+sort%3Aupdated-asc)
- [Desktop PRs on the engine](https://github.com/flutter/engine/pulls?q=is%3Aopen+is%3Apr+label%3A%22affects%3A+desktop%22+sort%3Aupdated-asc)
- [Desktop PRs on the framework](https://github.com/flutter/flutter/pulls?q=is%3Aopen+is%3Apr+label%3A%22a%3A+desktop%22+sort%3Aupdated-asc)

### Ecosystem team (`team-ecosystem`)

- [Incoming issue list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-ecosystem%2Cfyi-ecosystem+-label%3Atriaged-ecosystem+no%3Aassignee+-label%3A%22will+need+additional+triage%22+sort%3Aupdated-asc)
- [P0 list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-ecosystem+label%3AP0+sort%3Aupdated-asc)
- [PR list](https://github.com/flutter/packages/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-asc)

### Engine team (`team-engine`)

- [Incoming issue list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-engine%2Cfyi-engine+-label%3Atriaged-engine+no%3Aassignee+-label%3A%22will+need+additional+triage%22+sort%3Aupdated-asc)
- [P0 list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-engine+label%3AP0+sort%3Aupdated-asc)
- [PR list](https://github.com/flutter/engine/pulls?q=is%3Aopen+is%3Apr+draft%3Afalse+-label%3A%22Work+in+progress+%28WIP%29%22+-label%3A%22waiting+for+tree+to+go+green%22+-label%3A%22platform-web%22+-review%3Aapproved+-label%3A%22waiting+for+customer+response%22+NOT+%22Roll+Skia%22+NOT+%22Roll+Dart%22+NOT+%22Roll+Fuchsia%22+sort%3Aupdated-asc++-label%3A%22platform-web%22+) 

### Framework team (`team-framework`)

- [Incoming issue list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-framework%2Cfyi-framework+-label%3Atriaged-framework+no%3Aassignee+-label%3A%22will+need+additional+triage%22+sort%3Aupdated-asc)
- [P0 list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-framework+label%3AP0+sort%3Aupdated-asc)
- [PR list](https://github.com/flutter/flutter/pulls?q=is%3Aopen+is%3Apr+label%3Aframework+-label%3A%22f%3A+material+design%22+-label%3A%22f%3A+cupertino%22+sort%3Aupdated-asc+)

### Google Testing team (`team-google-testing`)

- [Incoming issue list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-google-testing%2Cfyi-google-testing+-label%3Atriaged-google-testing+no%3Aassignee+-label%3A%22will+need+additional+triage%22+sort%3Aupdated-asc)
- [P0 list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-google-testing+label%3AP0+sort%3Aupdated-asc)

### Go Router team (`team-go_router`)

- [Incoming issue list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-go_router%2Cfyi-go_router+-label%3Atriaged-go_router+no%3Aassignee+-label%3A%22will+need+additional+triage%22+sort%3Aupdated-asc)
- [P0 list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-go_router+label%3AP0+sort%3Aupdated-asc)
- [Package PRs](https://github.com/flutter/packages/pulls?q=is%3Apr+is%3Aopen+label%3A%22p%3A+go_router%22%2C%22p%3A+go_router_builder%22)

#### Infrastructure team (`team-infra`)

- [Incoming issue list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-infra%2Cfyi-infra+-label%3Atriaged-infra+no%3Aassignee+-label%3A%22will+need+additional+triage%22+sort%3Aupdated-asc)
- [P0 list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-infra+label%3AP0+sort%3Aupdated-asc)

### iOS platform team (`team-ios`)

- [Incoming issue list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-ios%2Cfyi-ios+-label%3Atriaged-ios+no%3Aassignee+-label%3A%22will+need+additional+triage%22+sort%3Aupdated-asc)
- [P0 list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-ios+label%3AP0+sort%3Aupdated-asc)

Apple's https://developer.apple.com/news should be periodically checked for updates that might affect us.

PRs are reviewed weekly across the framework, packages, and engine repositories:

* [iOS Framework PRs](https://github.com/flutter/flutter/pulls?q=is%3Aopen+is%3Apr+label%3Aplatform-ios+sort%3Acreated-asc+-is%3Adraft)
* [iOS Plugins PRs](https://github.com/flutter/packages/pulls?q=is%3Aopen+is%3Apr+label%3Aplatform-ios+sort%3Acreated-asc+-is%3Adraft)
* [iOS Engine PRs](https://github.com/flutter/engine/pulls?q=is%3Aopen+is%3Apr+label%3Aplatform-ios+sort%3Acreated-asc+-is%3Adraft)

### News Toolkit team (`team-news`)

- [Incoming issue list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-news%2Cfyi-news+-label%3Atriaged-news+no%3Aassignee+-label%3A%22will+need+additional+triage%22+sort%3Aupdated-asc)
- [P0 list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-news+label%3AP0+sort%3Aupdated-asc)

### Release team (`team-release`)

- [Incoming issue list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-release%2Cfyi-release+-label%3Atriaged-release+no%3Aassignee+-label%3A%22will+need+additional+triage%22+sort%3Aupdated-asc)
- [P0 list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-release+label%3AP0+sort%3Aupdated-asc)

#### Flutter Tool team (`team-tool`)

- [Incoming issue list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-tool%2Cfyi-tool+-label%3Atriaged-tool+no%3Aassignee+-label%3A%22will+need+additional+triage%22+sort%3Aupdated-asc)
- [P0 list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-tool+label%3AP0+sort%3Aupdated-asc)
- [PR list](https://github.com/flutter/flutter/pulls?q=is%3Aopen+is%3Apr+label%3Atool+sort%3Aupdated-asc+-is%3Adraft)

### Web platform team (`team-web`)

- [Incoming issue list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-web%2Cfyi-web+-label%3Atriaged-web+no%3Aassignee+-label%3A%22will+need+additional+triage%22+sort%3Aupdated-asc)
- [P0 list](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen+label%3Ateam-web+label%3AP0+sort%3Aupdated-asc)
- [PR list](https://github.com/pulls?q=is%3Aopen+is%3Apr+archived%3Afalse+user%3Aflutter+sort%3Aupdated-asc+label%3Aplatform-web)

Web issue triage is covered by two meetings. Urgent P0-P2 issues discussed at the team weekly. Everything else at a dedicated triage meeting. To reduce the amount of time people spend in meetings two optimizations are used:

* Issues labeled with `a: debugging` are looked at prior to the triage meeting and if that queue is empty the Dart team is notified so they don't need to attend.
* Frequently some team members volunteer to triage issues outside the triage meeting. If there are no issues in the queue the meeting is canceled.

## Adding a new team

To add a team:

* Create the `team-*`, `triaged-*`, and `fyi-*` labels with the same colors as other teams' labels.
* Add the team to the list of teams in the triage bot (the `GitHubSettings.teams` set).
* Add the team to the list of excluded labels in the link at the top of this page.
* Add a section above with the incoming issue list and P0 issue list.

# Critical triage

On a weekly basis, we go through the following lists:

* [P0](https://github.com/flutter/flutter/issues?q=is%3Aopen+label%3AP0+sort%3Aupdated-asc): all bugs should be assigned, and progress should be happening actively. There should be an update within the last week. If no progress is happening and owner cannot work on it immediately (e.g. they're on vacation, they're busy with their day job, family reasons, etc), find a new owner.
* [Bugs flagged for additional triage](https://github.com/flutter/flutter/issues?q=is%3Aopen+label%3A%22will+need+additional+triage%22+sort%3Aupdated-asc): figure out what should be done with the bug, then remove the `will need additional triage` label.
* [The stale PRs](https://github.com/pulls?q=is%3Aopen+is%3Apr+archived%3Afalse+user%3Aflutter+sort%3Aupdated-asc+-label%3Abacklog): examine the 25 least-recently updated PRs, if the least recently updated one was updated more than 2 months ago. Until early 2022, this ignores PRs with the `backlog` label, to allow teams time to catch up.

