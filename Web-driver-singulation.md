**_using module by make function which searches for the driver if it with null_**
  - checking if the drive is null
    - give the driver a null value at first to make the first run to initialize  the drive 
```
        private static AppiumDriver driver = null;
```

 - give static to make it easy to access 
 -then start the driver and build the appium server using

```
         AppiumServiceBuilder builder = new AppiumServiceBuilder().withLogFile(logFile); // Direct server logs to the specified file
         service = AppiumDriverLocalService.buildService(builder);
         service.start();  all this to make Appium server start and make it save all the logs in the file which I gave it the path 
```
      

- then using Appium utimator to give instructions about the device (physical or  simulator ) specification as 
      
```
      UiAutomator2Options options = new UiAutomator2Options();
                options.setDeviceName("sdk_gphone64_x86_64");
                options.setPlatformName("Android");
                options.setPlatformVersion("14");
                options.setAutomationName("UiAutomator2");
                options.setApp("D:\\TESTING\\appium\\AppiumFrameworkDesign\\mobileAppFormZero\\src\\test\\java\\AppPacakage\\Android 
                MyDemoAppRN.1.3.0.build-244.apk");
```
       

  -As above it gives all the specifications about mobile as in 
   - device name
   - type  of os ( Andriod & IOS)
   - version  of operation system as ( android 14)
   - the path of the app to install on mobile if you have the package as APK  for Android 
   - you can install the app from Google Play or App Store  but it will add more steps to open store  ( login with your account ) 
               then install it  on a mobile 

            
```
 driver = new AndroidDriver(service.getUrl(), options);
 driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
```

             
 - using this line of code to initialize the driver  ( android or Ios driver depending on  type of operation system in mobile ) 
              
   - you can use the appium driver  but some function is specified for Andriod operation or IOS operation
   -If the driver is initialized it will return the drive  

   - Then in hook handler make function step to run before any test cases to make it initialize the driver 

```
  public static void closeDriver() {
        if (driver != null) {
            logger.info("Closing Appium driver");
            driver.quit();
            driver = null;
        }
        if (service != null) {
            logger.info("Stopping Appium service");
            service.stop();
        }
    }
```
**This function is used to close the driver then close the Appium server 