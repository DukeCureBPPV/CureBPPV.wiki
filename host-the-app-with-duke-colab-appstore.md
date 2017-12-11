Our client wants to use [Duke CoLab Appstore](https://appstore.colab.duke.edu/) to host the app in the near future.

**Notice: this tutorial only works when it is written. Since Duke CoLab is still updating their system and instructions, anything may subject to potential changes.**

## Upload a build of the app to Duke CoLab Appstore

On the website of [Duke CoLab Appstore](https://appstore.colab.duke.edu/), there is a button at the bottom called `New App`. Click the button to create an new app. In the shown page, enter the required information of your app. Then click `Create App`. Notice the bundle identifier suffix you create for your app will be appended to `edu.duke.colab` to form the complete bundle identifier.

![Screen_Shot_2017-12-07_at_3.30.58_PM](/uploads/a734ebdbfe3efebe05211cf5cc90ab25/Screen_Shot_2017-12-07_at_3.30.58_PM.png)

Go back to the main page of the app store, you could see your app is shown in the app list. Click it and you will see a page like:

![Screen_Shot_2017-12-07_at_3.33.52_PM](/uploads/e97cd61e7abcb323af8946252e9820d6/Screen_Shot_2017-12-07_at_3.33.52_PM.png)

Click `Upload new version of my app` to upload a new version.

![Screen_Shot_2017-12-07_at_3.35.29_PM](/uploads/a83b8da2c510b76fd0230d63e0493674/Screen_Shot_2017-12-07_at_3.35.29_PM.png)

If you are developing in the normal iOS way, I believe its current instructions are enough for you to upload. For apps developed in React Native, you need to:

1. use Xcode to open your app `ios` folder.
2. Make sure you already have a schema that can build the app successfully.
3. For the working schema, go to `Product` -> `schema` -> `Edit Schema`, and in the open window, click `Duplicate Schema` in the bottom left corner. This is to create a same schema as the current working one. Name the duplicated schema as something like `XXXCoLabAppstore`. 
4. Edit the duplicated schema, in `Build` section, have everything unchecked but `Run`. Then go to the `Run` section, set `Build Configuration` as `Release`. Close the editing panel.
![Screen_Shot_2017-12-07_at_3.40.01_PM](/uploads/510ef7c27fa144682df4268631e729c4/Screen_Shot_2017-12-07_at_3.40.01_PM.png)
5. Open a terminal, `cd` to the `ios` folder of your react native project. Then type command: `xcodebuild -scheme XXXCoLabAppStore clean build CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO`. The argument for `-scheme` is the name you created for your duplicate schema.
6. Find the newly built `.app` file, most likely in the OSX default folder. Look that up in Xcode.
7. Upload the `.app` file to CoLab uploading page.
8. Wait for the app to be signed. (For the app signing, perhaps you've noticed in the build step, we specify no signing required. The mechanism for CoLab is that after you upload your app to their platform, they sign it with a Duke University account.)
9. Done!

**If you encounter any other issues during uploading, just go to the [help hours](https://colab.duke.edu/resources) of Duke CoLab and ask them for help.**

## Download the app from Duke CoLab AppStore

1. In the browser of your iPhone, go to the website "appstore.colab.duke.edu".
2. Find the app “CureBPPV”, and click its icon to enter its page.
3. Click the button “install on iPhone”, and there will be a login page for you to enter your duke netid and password.
4. After you login, you are able to download it.
5. After you download it, click the icon for the app on your iPhone. There will be a prompt saying something like “the developer is not trusted by your iPhone”.
6. To trust the developer, you need to go to `Settings` -> `General` -> `Device Management`. There you could find the app waiting for you to trust it.
7. After you trust the app, you can use the app in the usual way. 

In this way, you could invite others to install the app on their iPhones, as long as they are within the Duke system (have netid). And when future updates of the app are uploaded, users could re-download the app following the same procedure.