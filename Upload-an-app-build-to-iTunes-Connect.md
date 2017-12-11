# Upload an app build to iTunes Connect

To submit an app to Apple App Store, or simply use TestFlight, which is the official app testing tool provided by Apple, we need to submit a build of the app to our team’s iTunes Connect.

To do this, there are several steps:

1. Join the team, and the team should have access to its iTunes Connect.
2. Add an app to your account: [official doc](https://help.apple.com/itunes-connect/developer/#/dev2cd126805). During the process you need to fill out some information, and you may not be familiar with most of them (Bundle ID, SKU). Just search on Google for their definitions and how to create them. But be careful with them, since you cannot change them afterwards.
3. Upload a build of the app, via Xcode. 
 *  First update all app information (developer team, account, signing, app bundle id, version, build string) the same as what you created for the app in the previous step
 *  Create an archive for the app: [official doc](https://developer.apple.com/library/content/documentation/IDEs/Conceptual/AppDistributionGuide/UploadingYourApptoiTunesConnect/UploadingYourApptoiTunesConnect.html).
 *  Upload the app to iTunes connect: [official doc](http://help.apple.com/xcode/mac/current/#/dev442d7f2ca). During this process your apple developer role in the team should be “Admin”, download all the provisioning files for your account, and then create a distribution certificate for your app: [a StackOverflow post](https://stackoverflow.com/questions/31678028/can-an-apple-team-member-export-from-xcode-for-ios-distribution)
 *  After the app is uploaded, wait for some time for the processing to finish. When it finishes, you will receive an email from iTunes Store. Before that you may not see any sign of your uploaded app in iTunes Connect. Don’t panic.
4. Use TestFlight to invite internal and/or external users and test the app: [official doc](https://help.apple.com/itunes-connect/developer/#/devdc42b26b8).
 *  If you invite internal users in the team, you don’t need to go through the beta approval process of Apple. That means testers can get the app in a few minutes.
 *  If you invite external users, you need to have your app go through the beta approval process of Apple.
