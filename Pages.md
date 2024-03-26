## Pages in Appium

```
    public AppiumDriver driver = DriverManager.getDriver();

```
**To Call the the driver   in basic page then  use it in the pages which extend form it 

```
    public WebElement findeElment(By locater) {
        return driver.findElement(locater);
    }
public List<WebElement>findListOfElements(By locater){
   return driver.findElements(locater);

```
This function is use to find element it instead to pass the driver in page to use it  and it return on element or more than one element form locater 

```
   public WebElement findElement(By[] locators) {
        for (By locator : locators) {
            List<WebElement> elements = driver.findElements(locator);
            if (!elements.isEmpty()) {
                // Return the first element if found
                return elements.get(0);
            }
        }
        // Throw an exception or return null if no element was found using any of the locators
        throw new NoSuchElementException("No element found using the given locators");
    }
```
**It use to return on elements but use more than one locator to find it**

```
public void verticalScroll() {
        // Adjust these values as needed for your app
        int startPercentageY = 80; // Start from 80% of the height (bottom)
        int endPercentageY = 20; // End at 20% of the height (top)
        int duration = 500; // Milliseconds

        int width = driver.manage().window().getSize().width;
        int height = driver.manage().window().getSize().height;

        int startX = width / 2;
        int startY = (int) (height * startPercentageY / 100);
        int endY = (int) (height * endPercentageY / 100);

        new TouchAction((PerformsTouchActions) driver)
                .press(point(startX, startY))
                .waitAction(waitOptions(Duration.ofMillis(duration)))
                .moveTo(point(startX, endY))
                .release()
                .perform();
    }

    public void scrollToElement(By locator, int maxSwipes) {
        int swipes = 0;
        while (driver.findElements(locator).isEmpty() && swipes < maxSwipes) {
            verticalScroll();
            swipes++;
        }
    }
```
**Those 2 functions are used to scroll**

1: the first one 
   - is to scroll vertically by calculating the width and height of the screen starting from a specific point and then scrolling to specific % 

2: The second one 
   - it uses the first one and makes it scroll  at least one time till it finds the element which I passed to the method 

 
```
 public void verticalScrollAdjusted() {
        boolean canScrollMore = false;
        try {
            canScrollMore = (Boolean) ((JavascriptExecutor) driver).executeScript("mobile: scrollGesture", ImmutableMap.of(
                    "left", 904, "top", 1031, "width", 300, "height", 400, // Adjusted width and height based on left+width and top+height
                    "direction", "down",
                    "percent", 7.0
            ));
            System.out.println("Can scroll more? " + canScrollMore);
        } catch (Exception e) {
            System.err.println("Scroll gesture failed: " + e.getMessage());
        }

    }
```
**This method is used to scroll down using bounds I give it to the function using java script** 