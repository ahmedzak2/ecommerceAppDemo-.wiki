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
          driver = DriverManager.getDriver();

    }
 ```

1: it is used before calling the driver  by initiating an instance of the extent report  to make it start recording test cases 
2: Create instance ExtentSparkReporter  to make configuration of extent report  as 
   - set document title 
   - set Report Name 
   -  set the theme and colour of the report 
    

### I use in this project dependency which initiates the extent report automatic  by ##
1: create file extent-config.xml   which have 
  - set document title 
   - set Report Name 
   -  set the theme and colour of the report 

 2: extent.properties which has those 

 ```
extent.reporter.spark.start=true
extent.reporter.spark.out=src/test/test-output/SparkReport/Spark.html
extent.reporter.spark.config=src/test/resources/extent-config.xml
screenshot.dir=test-output/screenshots/
screenshot.rel.path=../screenshots/
 ```

it tells to spark report and path of output and path of config and path of output for screenshots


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

 It uses this function to take screenshots in case the scenario failed in the extent report 
## How to take screen shot 

```
    public String takeScreenshot(AppiumDriver driver, String screenshotName) {
        File srcFile = ((TakesScreenshot)driver).getScreenshotAs(OutputType.FILE);
        String path = System.getProperty("user.dir") + "/screenshots/" + screenshotName + ".png";
        File destination = new File(path);
        try {
            FileUtils.copyFile(srcFile, destination);
            return path;
        } catch (IOException e) {
            e.printStackTrace();
            return "Failed to capture a screenshot: " + e.getMessage();
        }
    }
```

**This method is used to take screenshot by using driver & library to save the screenshot in File**

and add the path of the destination  file then copy the screenshot in this file 

```
  public byte[] getByteScreenshot() throws IOException
    {
        File src = ((TakesScreenshot) DriverManager.getDriver()).getScreenshotAs(OutputType.FILE);
        byte[] fileContent = FileUtils.readFileToByteArray(src);
        return fileContent;
    }
```
**To make the file as 64 byte to make it easy to process**
