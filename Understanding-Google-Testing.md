"Google testing" is the test suite that Google runs to test a flutter pull request against their internal code base. This check shows up as one of the many check runs at the bottom of a open pull request.

![Screenshot 2023-02-24 at 3 45 33 PM](https://user-images.githubusercontent.com/38773539/221321907-edaca6c3-2165-4bfe-b436-00fcd64e820e.png)

## Google testing latency (2 hours total)

1. Triggering google testing (30 minutes)

   Google Testing does not start until a Flutter hacker has approved the PR. (This rule applies regardless of who the author is.)
After the PR is approved, it takes an average of 25 minutes for "Google Testing" to show up in the check runs.

2. Running google testing (30 minutes)

   A subset of tests have been selected to run on presubmit as our smoke test suite. This gives quick, high coverage for PRs without running everything.

3. Propagating results back to Github (60 minutes)

   Once Google Testing finishes, it takes up to 1 hour for the results to be propagated back to Github. Once the result is available on Github, it will show "Google Testing" as either "success" or "failure".

## Common issues

### The check has been stuck pending for several hours

Try rebasing your PR with tip of tree. If your PR is older than what's in Google, there can be merge conflicts that cannot be resolved. This is a known bug that we're working on.

If an internal patch was applied to your PR, that is know to break the check as well.

### There's goldens failures on my PR, but those are expected

If a Googler has verified the goldens are expected, the Googler can update internally the check to passing. This will indicate that we should accept the scubas. However, once merged, this will go through a second round of review as our smoke test suite only runs a subset of the codebase.

### My PR got reverted due to it breaking Google, but the check never ran on presubmit!

This is a rare race condition where your PR was submitted shortly after getting approved. Due to the infra only scraping every 30 mins, you can submit without it ever running. We suggest using the "autosubmit" label as it'll ensure this check gets run before submitted.

### I am a Googler, I don't want Google Testing to run and how do I manually set Google Testing to pass?

1. On your Pull Request, find the failed Google Testing check, and click on "details".
![Screenshot 2023-09-16 at 10 14 02 PM](https://github.com/flutter/flutter/assets/38773539/b33e0e5f-e082-453d-9a12-8c98b9c25541)


2. At the bottom of details page, click on "View more details on Flutter Roll on Borg" and navigate to FRoB dashboard. <br />
![Screenshot 2023-09-12 at 5 10 11 PM](https://github.com/flutter/flutter/assets/38773539/9a91f43c-e7ce-46a9-8a19-1407e049cbd7)

3. Finally, on FRoB dashboard click the "set Github Status" button to set Google Testing to pass.

![Screenshot 2023-09-12 at 5 13 26 PM](https://github.com/flutter/flutter/assets/38773539/afaac7f9-6528-42b6-9275-e572ff0037ac)

**Note:** Only override Google Testing when it is low risk. It is not recommended to override Google Testing if your PR is going to cause many internal failures after merge, in which case it might get reverted. Try using [the other two options listed in the FAQ section](https://github.com/flutter/flutter/wiki/Understanding-Google-Testing#my-cl-reached-max-number-of-retry-why-and-how-do-i-resolve-this) 

### I am a Googler, how do I file internal bugs?

go/file-frob-bug

## FAQ

### My CL reached max number of retry, why and how do I resolve this?

Reaching max number of retry implies that some unrecoverable errors have happened. Please ask a Googler to investigate.

One of the most common cause of such an error is a merge conflict. A merge conflict could happen when the base commit of your pull request is newer than the base commit of flutter in Google code base. 

![1-webhook-Page-12 drawio](https://github.com/flutter/flutter/assets/38773539/95b8a697-dff6-477e-bbbe-41d693d1393b)

For example, as shown in the picture: suppose your pull request has a base commit of B and a head commit of C, then the content of your
pull request would be `diff: B -> C`. Now, suppose the latest flutter commit in Google codebase is at commit A. When Google Testing tests the content of your pull request against the internal codebase, we patch the file diff `B->C` to the base commit A. And therefore a merge conflict happens. Since merge conflicts could not be resolved without human intervention, Google Testing would quickly exhaust the max number of retries.

### **To resolve a merge conflict, there are three ways**:

#### 1. wait for commits in Google codebase to catch up, and then rerun Google Testing.<br />
1.1. When to rerun?<br />
After flutter rolls land in google codebase. If you subscribe to the g/flutter-rolls mailing list, you will get an email when a new flutter roll lands in google codebase. The merge conflict is resolved when a flutter roll lands in google codebase and fills in the commit gap between the base commits.<br /><br />
1.2 How to rerun?<br />
You can push an empty commit to rerun Google Testing. For example, `git commit --allow-empty -m "rerun Google Testing"`.<br /><br />
1.3 why the wait?<br />
As time goes on, more flutter commits roll into Google codebase through flutter rolls. Therefore the commits gap in between google codebase and github is filled, and merge conflict might be resolved. <br />However, if flutter rolls are blocked and lagging with a high latency (you can observe the latency on the frob dashboard), a merge conflict is likely to happen. <br />

#### 2. If you are a Googler, you can override Google testing and manually set it to pass.<br />
2.1 how to override?<br />
https://github.com/flutter/flutter/wiki/Understanding-Google-Testing#i-am-a-googler-i-dont-want-google-testing-to-run-and-how-do-i-manually-set-google-testing-to-pass. <br /><br />
2.2 when to override?<br />
Only override Google Testing when it is low risk. It is not recommended to override Google Testing if your PR is going to cause many internal failures after merge, in which case it might get reverted.<br />

3. rebase to an older commit and run Google Testing<br />
3.1 which commit to rebase?<br />
Rebase you pull request to the latest commit in Google codebase (commit A in the diagram example above), and rerun Google Testing using that base commit. You might need to resolve merge conflict in your PR when rebasing to an older commit.<br /><br />
3.2 How to find latest commit in Google codebase?<br />
You can find the lastest commit in Google codebase by finding the latest commit on the most recent release candidate branch (branches with the name flutter-x.y-candidate.z)<br /><br />
3.3 how to rebase?<br />
`git rebase <commit>`. When submitting the pull request, rebase to head and ignore Google Testing. <br />

why do we not pull in the base commits when running Google Testing?<br />
As shown in the diagram example above, when running Google Testing, if we patch commits from A to B into Google codebase, then we can test file diff B->C without a merge conflict.
However, as reported by users, when a commit within the A->B interval breaks, Google Testing break. Users are frustrated when a test on the pull request (B->C) fail because of unrelated file changes (A->B) pulled in while updating the base commit. As a result, Google Testing has removed the logic to pull in and update base commit when running Google Testing.

Future work: <br />
In the future, we are planning to offer users the option to choose whether or not to pull in base commits when running Google Testing. If a user choose to pull in base commits when running Google Testing, the user acknowledges that the test could fail due to errors within the base commits.

### When does a premerge pull request need rebase?
![1-webhook-Page-11 drawio (1)](https://user-images.githubusercontent.com/38773539/222856041-371def88-4b30-450f-8124-f83a0af18d3a.png)

The Google Testing system maintains a cutoff
commit. By comparing with this cutoff commit, Google Testing only processes commits that are AFTER
the cutoff commit, and ignores commits BEFORE this cutoff commit. When flutter
commits land in google's internal codebase from Github, the cutoff commit
is also updated and moved to a more recent commit.

Let's look at an example. Suppose the base commit of a flutter pull request
branches off the main branch at "PR base commit" in the picture, and at this
point the cutoff commit sits at "Google codebase commit cutoff 1". In this scenario,
the Pull Request will be successfully processed by Google Testing because the base commit
of the pull request is AFTER the commit cutoff in google codebase.

Suppose later some flutter commits landed in google codebase from Github, and the commit cutoff moves to "Google 3
commit cutoff 2" in the picture. In this scenario, this premerge pull request
will be ignored because the base commit of the premerge pull request is now
BEFORE the commit cutoff in google codebase.

Therefore, Google Testing runs a check on the base commit of the premerge pull request,
and compare it with the current google codebase cutoff commit. Google Testing will hint PR authors to
rebase the pull request when the base commit is outdated.

## My question isn't here, who can I ask?

In [#hackers-infra](https://discord.com/channels/608014603317936148/608021351567065092), please ping @xilaizhang.