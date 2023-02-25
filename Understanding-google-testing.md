"Google testing" is the test suite that Google runs to test a flutter pull request against the Google3 internal code base. This check shows up as one of the many check runs at the bottom of a open pull request.

![Screenshot 2023-02-24 at 3 45 33 PM](https://user-images.githubusercontent.com/38773539/221321907-edaca6c3-2165-4bfe-b436-00fcd64e820e.png)

## google testing latency
1. triggering google testing: (~25 min)

   Google Testing does not start until a Flutter hacker has approved the PR.
After the PR is approved, it takes an average of 25 minutes for "Google Testing" to show up in the check runs.

2. Running google testing (~ ? minutes)

   Depending on the number of test targets affected by the flutter pull request, Google Testing could run a single test or it could run thousands of tests. Therefore it takes an indefinite amount of time to run Google Testing.

3. Propagating results back to Github (~27.5 min)

   Once Google Testing finishes, it takes anywhere between 0 to 55 minutes for the results to be propagated back to Github. Once the result is available on Github, it will show "Google Testing" as either "success" or "failure".