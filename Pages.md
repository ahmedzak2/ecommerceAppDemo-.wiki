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

   public void scrollToElements(By[] locators, int maxSwipes) {
        int swipes = 0;
        boolean elementFound = false;

        // Loop until either an element is found or the max number of swipes is reached
        while (!elementFound && swipes < maxSwipes) {
            // Iterate through all locators to check if any element is displayed
            for (By locator : locators) {
                if (!driver.findElements(locator).isEmpty() && driver.findElement(locator).isDisplayed()) {
                    elementFound = true;
                    break; // Exit the for-loop if an element is found
                }
            }

            if (!elementFound) {
                verticalScroll(); // Scroll if no element was found
                swipes++;
            }
        }

        if (!elementFound) {
            System.out.println("None of the elements were found after " + maxSwipes + " swipes.");
        }
    }


```
**Those 2 functions are used to scroll**

1: the first one 
   - is to scroll vertically by calculating the width and height of the screen starting from a specific point and then scrolling to specific % 

2: The second one 
   - it uses the first one and makes it scroll  at least one time till it finds the element which I passed to the method 

3: The third one is the same as the second one but it uses more than one locator to find one element 
 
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
**This method is used to scroll down using bounds I give it to the function using javascript** 



```
public void clickFirstAvailableElement(By[] locators) {
        for (By locator : locators) {
            List<WebElement> elements = driver.findElements(locator);
            for (WebElement element : elements) {
                if (element.isDisplayed() && element.isEnabled()) {
                    element.click();
                    return; // exit after the first successful click
                }
            }
        }
        throw new NoSuchElementException("No clickable element found using provided locators.");
    }

    public void pressFirstAvailableElement(By[] locators) {
        for (By locator : locators) {
            List<WebElement> elements = driver.findElements(locator);
            for (WebElement element : elements) {
                if (element.isDisplayed() && element.isEnabled()) {
                    // Create a new TouchAction object
                    TouchAction touchAction = new TouchAction((PerformsTouchActions) driver);
                    // Perform press action on the element
                    touchAction.press(ElementOption.element(element)).release().perform();
                    return; // Exit after the first successful press
                }
            }
        }
        throw new NoSuchElementException("No pressable element found using provided locators.");
    }

```
**These two method are using  to get locators then find the first element which comes back then press/click on it ( the locators return more than one element)** 


### There 3 way or more to find elements 

```
    private By[] cart = new By[]{
            By.xpath("//android.view.ViewGroup[@content-desc='cart badge']/android.widget.ImageView"),
            By.xpath("//android.view.ViewGroup[@content-desc='cart badge']"),
            // By.id("00000000-0000-0132-ffff-ffff0000002a")
    };
    private By priceOfitem = By.xpath("(//android.widget.TextView[@content-desc='product price'])[1]"); // Corrected
    private AppiumBy totalCheckout = new AppiumBy.ByAccessibilityId("total price");
    
```
- As in examples the first one is have more than one locator then use them to find elements 
-  the second one is by XPath 
- the third one is by using AppiumBy Accesssiviltiy Id which is unique for mobile only 

```
    public double calculateTotal(List<String> itemPrices) {
        double total = 0.0;

        for (String price : itemPrices) {
            try {
                // Remove any currency symbols or commas before parsing
                String sanitizedPrice = price.replaceAll("[^\\d.]", "");
                total += Double.parseDouble(sanitizedPrice);
                System.out.println("price is :" + total);
            } catch (NumberFormatException e) {
                System.err.println("Error parsing price: " + price);
            }
        }

        return total;
    }
```

**This method is used to get a number as double by taking string then remove all Char or symbol on it and return the number to calculate the prices of items 