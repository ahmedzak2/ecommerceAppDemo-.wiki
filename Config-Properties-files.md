## Config Properties files using design pattern WebDriver singleton 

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

** This is used to make 
1: Properties properties = new Properties();: Creates a new Properties object which will be used to load and store the properties from the specified file.

2: try (InputStream input = new FileInputStream(propertiesFilePath)) {: This line initiates a try-with-resources block that ensures the InputStream is 

3: automatically closed after the try block is exited, either normally or because of an exception.

4: properties.load(input);: Loads the properties from the input stream into the Properties object.

5: catch (IOException ex) {: Catches IOException, which is thrown if there are issues reading the file (e.g., file not found, access issues).

ex.printStackTrace();: Prints the stack trace of the exception to standard error. This is a basic form of error handling, primarily useful for debugging.

