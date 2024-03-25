Welcome to the ecommerceAppDemo- wiki!
# Appium project 
## Using Web driver singleton 
**_using module by make function which searches for the driver if it with null_**
  - checking if the drive is null
    - give the driver a null value at first to make the first run is to initialize  the drive 
      - private static AppiumDriver driver = null;
        - give static to make it easy to access 
     -then start the driver and build the appium server using 
        - AppiumServiceBuilder builder = new AppiumServiceBuilder().withLogFile(logFile); // Direct server logs to the specified file
        - service = AppiumDriverLocalService.buildService(builder);
        - service.start();  all this to make Appium server start and make it save all the logs in file which I gave it the path 
     - then using Appium utimator to give instructions about the device (physical or  simulator ) specification as 
        -UiAutomator2Options options = new UiAutomator2Options();
                options.setDeviceName("sdk_gphone64_x86_64");
                options.setPlatformName("Android");
                options.setPlatformVersion("14");
                options.setAutomationName("UiAutomator2");
                options.setApp("D:\\TESTING\\appium\\AppiumFrameworkDesign\\mobileAppFormZero\\src\\test\\java\\AppPacakage\\Android 
                MyDemoAppRN.1.3.0.build-244.apk");


