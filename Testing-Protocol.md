# Here is how we test the Green Up App
## Preparation
1. Slack the email address on your Apple account to the Tech Lead (@John Need) 
1. Have a GitHub account
1. If you're using an iPhone, download the TestFlight app.  John will have set up access to the app for you. 
1. If you have an Android, download the Expo app, and scan [This QR Code](https://expo.io/@c4btv/Green-Up-Vermont?release-channel=qa)
1. Await an email from John with testing targets when a new App version is made available. 

## Testing Setup
1. On your computer, open up a tab with the [Issues from this Repo](https://github.com/codeforbtv/green-up-app/issues). Pin it. 
1. Open another tab with the testing targets John sent to you. Pin it. 
1. In a text editor, enter [testing environment details](/testing-environment-details) to paste into issues. 

## Found a Bug?
1. When you hit a bug, click the green "New Issues" button in the Issues tab. 
1. Title the issue something descriptive (Crash on Message Reload). 
1. You'll see a set of existing issues.  Do any of them look like the same one you're reporting? Click on it if so. 
1. Enter steps to reproduce the error.  Example: 
`<blockquote><ol>
<li>Log in</li>
<li>Tap Teams</li>
<li>Tap New Team</li>
<li>Add details and Save team</li>
<li>App crashes to the Expo window, flashes twice, then starts the app back up.</li>
</ol></blockquote>`
1. Paste your [testing environment details](/testing-environment-details).  