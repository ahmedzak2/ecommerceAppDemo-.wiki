## Hook Handler
**_You using the hook handler to insert all annotation you need as before/after for cucumber_**

  - Using before  and give the order number 
    - we give the order number if I have more than one before giving it order to determine the order of before working 
  
  ```
    public void setup() throws MalformedURLException {
        driver = DriverManager.getDriver();
 ```
 using the function on annotation before and give it order 0 or one to make it working as first function 
  - it will go to driver class then call the function getDriver() if the driver is initialized it will call it back if not it will initialize it  then 
    return the driver
  - 

## before and initialize extent report manual 
 ```
public void setupExtentReport() throws IOException {
        ExtentSparkReporter sparkReporter = new ExtentSparkReporter("mobileExtentReports.html");
        extentReports = new ExtentReports();
        extentReports.attachReporter(sparkReporter);
        sparkReporter.config().setDocumentTitle(" Ecommerce  regression Report");
        sparkReporter.config().setReportName("regression package ");
         sparkReporter = new ExtentSparkReporter("extentReports.html");
       // sparkReporter.loadConfig(new File("path/to/extent-config.xml"));

    }
 ```



## After Function 
 ```

 public void tearDown(Scenario scenario) throws IOException {
  if(scenario.isFailed())
        {
            scenario.attach(getByteScreenshot(), "image/png", scenario.getName());
        }
        DriverManager.closeDriver();

    }
 ```

 It uses this function to take screen shot in case the scenario failed in extent report 
