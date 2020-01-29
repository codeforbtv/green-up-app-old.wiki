## Quick links:
[Running the latest version of the App](#running-the-latest-version-in-apple-devices)

[Testing - Local Setup](#testing-local-setup)

[How to document a test](#how-to-document-a-test)

[Reporting Bugs](#found-a-bug)


### Preparation
1. Create a GitHub account, join our Slack channel `#green-up`
1. To access the app, Slack your email address associated with your AppleId to the Tech Lead (@John Need) 
1. If you're using an iPhone, download the TestFlight app.  John will enable access to the beta app for you. Find further information at [TestFlight](https://testflight.apple.com) 
1. If you have an Android, download the Expo app, and scan [This QR Code](https://expo.io/@c4btv/Green-Up-Vermont?release-channel=qa)
1. When a new app version is made available, our slack channel will display a new commit to the repository - you can do a quick search by using the following parameters: `in:#green-up has:link from:@GitHub`
1. Regardless of which area you will test, you will need to create a login in the beta Green Up Vermont App 

### Running the latest version in Apple devices
1. Delete your current beta version
1. Open TestFlight
1. Download the beta application + open it

## Testing - Local Setup
1. On your computer, open up a tab with the [Issues from this Repo](https://github.com/codeforbtv/green-up-app/issues). Pin it. 
1. Open another tab with the testing targets you have agreed to cover in this [test plan](https://docs.google.com/spreadsheets/d/1kxZg8O7jArHhJcIu6R2f0uPz8SSl5BP2ymJNPdc3uz8/edit?usp=sharing). Pin it. Duplicate the feature you will test and save the new page replacing `template` with your initials. 
1. In a text editor, enter [test device details](https://github.com/codeforbtv/green-up-app/wiki/Test-Device-Details) to report new issues.

### How to document a test?
1. Open the [test plan](https://docs.google.com/spreadsheets/d/1kxZg8O7jArHhJcIu6R2f0uPz8SSl5BP2ymJNPdc3uz8/edit?usp=sharing) document
1. Select a test to follow, then right click - duplicate the plan you will be working with
1. Replace 'template' in the file name you just created and add your initials ie: `Login Template` will become `Login AC`
1. Fill in the information in cell D1 - D5 
1. Use the statuses specified in cells G2 - G5 to signal if a test passed `P`, needs to be re-tested `R`, or is failing `F`. Fill column C with the status.
1. Send screen shots if possible

### Found a Bug?
**If you are using TestFlight:**
1. Take a screenshot 
1. Add any relevant highlights using the editor function
1. Send it to the developers - first option in the share menu
1. Add a description relevant to the bug 

**If you prefer using Github:**
1. When you hit a bug, go to Issues > "New Issues" in GitHub. Then click on the Bug report Get Started button.
1. Title the issue something descriptive (Crash on Message Reload) + operating system. 
1. If you have access to the beta service to find similar issue, use it to see a set of existing issues.  Do any of them look like the same one you're reporting? Click on it and confirm that it is indeed the same issue. 
1. Describe the Bug following this [Issue Format](https://github.com/codeforbtv/green-up-app/wiki/Issue-Details) using [Markdown Syntax](https://www.markdownguide.org/basic-syntax/)
1. Include your [testing environment details](https://github.com/codeforbtv/green-up-app/wiki/Test-Device-Details).  