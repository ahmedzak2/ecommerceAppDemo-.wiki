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


```
    public static synchronized ConfigReader getInstance(String propertiesFilePath) {
        // Use the properties file path as the key to store/retrieve instances
        if (!instances.containsKey(propertiesFilePath)) {
            instances.put(propertiesFilePath, new ConfigReader(propertiesFilePath));
        }
        return instances.get(propertiesFilePath);
    }
````

1: This pattern ensures that for any given properties file path, only one ConfigReader instance is created and reused, providing a consistent point of access to the properties defined within that file. Let's break down how it works and discuss its implications:

- The method is synchronized, which means that it locks on the class's monitor to prevent multiple threads from entering the method simultaneously. This is crucial for thread safety, ensuring that only one instance per properties file path is created, even in a multi-threaded environment.
-  It first checks if an instance associated with the given propertiesFilePath already exists in the instances map. This map serves as a registry of instantiated ConfigReader objects
- If there is no instance associated with the given file path, it creates a new ConfigReader instance using the private constructor and the provided file path and then stores this instance in the instance map
- it returns the instance from the map, whether it was just created or already existed.

