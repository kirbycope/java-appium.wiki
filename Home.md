## Run Tests Locally
To run a test locally you will need two things setup first:
1. Start Appium server
  1. Open Appium Desktop
  1. Select “Start Server vX.X.X“
1. Start Android Virtual Device
  1. Open Android Studio
  1. Select “Tools” → “Android” → “AVD Manager”
  1. Select ▶ (Play) for the AVD you wish to use
    1. After the device has booted, you can close Android Studio and the Android Virtual Device Manager window
Now you should be ready to run the test.
1. Next to the test method click ▶ (Play)
1. Select “Run ‘test001()'”
   1. The project will build and then TestNg will run the selected test
1. The results will be displayed in the TestNg pane of Intellij

## Run on Amazon Device Farm
Your Appium Java TestNG tests must be contained in a .zip file before you upload them to Device Farm. The  necessary code has already been added to the project in previous sections (above).
1. Open TestBase.java
1. Comment out the lines of code starting with capabilities.setCapability
   1. The capabilities will be defined by Amazon
1. Select “View” → “Tool Windows” → “Maven Projects”
1. Select the button for “Execute Maven Goal”
1. Type clean install -DskipTests=true and then select “Execute”
1. In the console output look for where the “zip-with-dependencies” was saved
   1. This .zip file is the one you’ll upload (along with the .apk) to Device Farm

### Use the Device Farm console to upload your tests
1. Sign in to the Device Farm console at https://console.aws.amazon.com/devicefarm.
1. In the list of projects, choose the option next to the project where you want to upload your tests.
   1. Tip: If the list of projects is not displayed, then on the secondary navigation bar, for Projects, choose the name of the project where you want to upload your tests.
1. To create a new project, follow the instructions in Create a Project.
1. If the Create a new run button is displayed, then choose it.
1. On the Choose your application page, choose Upload.
1. Browse to and choose your Android app file. The file must be an .apk file.
1. Choose Next step.
1. On the Configure a test page, choose Appium Java TestNG, and then choose Upload.
1. Browse to and choose the .zip file that contains your tests. The .zip file must follow the format described in Prepare Your Android Appium Java TestNG Tests.
1. Choose the Appium version you are using from the Appium version dropdown list.
1. Choose Next step, and then complete the remaining on-screen instructions to select devices and start the run.