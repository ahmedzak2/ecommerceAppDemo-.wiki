## Config Properties files using design pattern WebDriver singleton 

### which about 
- Singleton Pattern with Multiple Instances: Implements a singleton pattern that allows multiple instances of ConfigReader, each associated with a different properties file path. This is achieved through a static Map that stores instances keyed by their properties file paths.

- Private Constructor: The constructor is private to prevent instantiation from outside the class, ensuring control over instance creation through the getInstance method.

- Static Instance Retrieval Method: The getInstance method provides a synchronized mechanism to create or retrieve a singleton instance based on the properties file path. This method ensures that only one instance per properties file path is created and stored in the instances map.

- Property Retrieval Method: The getProperty method allows retrieving the value of a property by its key.

- File Encoding to Base64: The static method encodeFileToBase64Binary converts the content of a provided File object to a Base64-encoded string. This method could be useful for encoding file contents for transmission over protocols that are not binary-safe.


```
private static final Map<String, ConfigReader> instances = new HashMap<>();

    // Private constructor to prevent direct instantiation
    public ConfigReader(String propertiesFilePath) {
        properties = new Properties();
        try (InputStream input = new FileInputStream(propertiesFilePath)) {
            properties.load(input);
        } catch (IOException ex) {
            // Consider more robust error handling or fallback logic here
            ex.printStackTrace();
        }
    }
```

**This is used to make**

1:Properties properties = new Properties();: Creates a new Properties object which will be used to load and store the properties from the specified file.

2:try (InputStream input = new FileInputStream(propertiesFilePath)) {: This line initiates a try-with-resources block that ensures the InputStream is 

3: automatically closed after the try block is exited, either normally or because of an exception.

4: properties.load(input);: Loads the properties from the input stream into the Properties object.

5: catch (IOException ex) {: Catches IOException, which is thrown if there are issues reading the file (e.g., file not found, access issues).

ex.printStackTrace();: Prints the stack trace of the exception to standard error. This is a basic form of error handling, primarily useful for debugging.

