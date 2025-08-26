# Error Handling

This guide covers error handling in BDEngineParser, including exception types, common error scenarios, and best practices.

## Exception Types

### BDEngineParsingException

The primary exception thrown by BDEngineParser for parsing-related errors.

**Package:** `dev.twme.bdengineparser.exception.BDEngineParsingException`

**Inheritance:** `Exception`

#### Common Error Scenarios

1. **Invalid File Path**
   ```java
   try {
       parser.parseFromFile("non_existent_file.json");
   } catch (BDEngineParsingException e) {
       // Error: "Invalid file path: non_existent_file.json"
   }
   ```

2. **File Reading Errors**
   ```java
   try {
       parser.parseFromFile("/protected/file.json");
   } catch (BDEngineParsingException e) {
       // Error: "Error reading file: /protected/file.json"
   }
   ```

3. **JSON Syntax Errors**
   ```java
   try {
       parser.parseJsonString("{ invalid json }");
   } catch (BDEngineParsingException e) {
       // Error: "Error parsing JSON string: Invalid JSON syntax."
   }
   ```

4. **Base64 Decoding Errors** (.bdengine files)
   ```java
   try {
       parser.parseBDEngineString("invalid_base64");
   } catch (BDEngineParsingException e) {
       // Error: "Invalid base64 encoding in BDEngine data."
   }
   ```

5. **Gzip Decompression Errors** (.bdengine files)
   ```java
   try {
       parser.parseBDEngineString("dmFsaWQgYmFzZTY0IGJ1dCBub3QgZ3ppcA==");
   } catch (BDEngineParsingException e) {
       // Error: "Error decompressing gzip data in BDEngine format."
   }
   ```

6. **Null Results**
   ```java
   try {
       parser.parseJsonString("null");
   } catch (BDEngineParsingException e) {
       // Error: "Parsed result is null. The JSON might represent a null value or be empty in an unexpected way."
   }
   ```

### IllegalArgumentException

Thrown for invalid method parameters.

#### Common Scenarios

1. **Null Parameters**
   ```java
   try {
       parser.parseFromFile(null);
   } catch (IllegalArgumentException e) {
       // Error: "File path cannot be null or empty."
   }
   ```

2. **Empty Parameters**
   ```java
   try {
       parser.parseFromFile("");
   } catch (IllegalArgumentException e) {
       // Error: "File path cannot be null or empty."
   }
   ```

3. **Invalid Rotation Axis**
   ```java
   try {
       parser.createAxisAngleRotationMatrix(0.0f, 0.0f, 0.0f, Math.PI);
   } catch (IllegalArgumentException e) {
       // Error: "Axis vector has zero length"
   }
   ```

## Error Handling Best Practices

### 1. Specific Exception Handling

Handle different types of errors appropriately:

```java
try {
    List<ProjectElement> elements = parser.parseFromFile("project.json");
    // Process elements
} catch (IllegalArgumentException e) {
    // Handle parameter validation errors
    logger.error("Invalid parameter: " + e.getMessage());
    showUserError("Please check the file path and try again.");
} catch (BDEngineParsingException e) {
    // Handle parsing errors
    logger.error("Parsing failed: " + e.getMessage(), e);
    
    if (e.getMessage().contains("file path")) {
        showUserError("File not found. Please check the path.");
    } else if (e.getMessage().contains("JSON syntax")) {
        showUserError("Invalid file format. Please check the file content.");
    } else {
        showUserError("Failed to parse the file: " + e.getMessage());
    }
}
```

### 2. Logging and Debugging

```java
import java.util.logging.Logger;
import java.util.logging.Level;

private static final Logger logger = Logger.getLogger(MyClass.class.getName());

try {
    List<ProjectElement> elements = parser.parseFromFile(filePath);
    logger.info("Successfully parsed " + elements.size() + " root elements");
} catch (BDEngineParsingException e) {
    logger.log(Level.SEVERE, "Failed to parse BDEngine file: " + filePath, e);
    
    // Log additional context
    logger.info("File size: " + new File(filePath).length() + " bytes");
    logger.info("File exists: " + new File(filePath).exists());
    
    throw e; // Re-throw if needed
}
```

### 3. Graceful Degradation

```java
public List<ProjectElement> safeParseFile(String filePath) {
    try {
        return parser.parseFromFile(filePath);
    } catch (BDEngineParsingException | IllegalArgumentException e) {
        logger.warning("Failed to parse file, returning empty list: " + e.getMessage());
        return new ArrayList<>();
    }
}
```

### 4. User-Friendly Error Messages

```java
public class ParseResult {
    private final List<ProjectElement> elements;
    private final String errorMessage;
    private final boolean success;
    
    // Constructors and methods...
}

public ParseResult parseWithResult(String filePath) {
    try {
        List<ProjectElement> elements = parser.parseFromFile(filePath);
        return new ParseResult(elements, null, true);
    } catch (IllegalArgumentException e) {
        return new ParseResult(null, "Invalid file path provided.", false);
    } catch (BDEngineParsingException e) {
        String userMessage;
        if (e.getMessage().contains("file path")) {
            userMessage = "The specified file could not be found.";
        } else if (e.getMessage().contains("JSON syntax")) {
            userMessage = "The file appears to be corrupted or in an invalid format.";
        } else if (e.getMessage().contains("base64")) {
            userMessage = "The .bdengine file appears to be corrupted.";
        } else {
            userMessage = "An error occurred while reading the file.";
        }
        return new ParseResult(null, userMessage, false);
    }
}
```

### 5. Retry Mechanisms

```java
public List<ProjectElement> parseWithRetry(String filePath, int maxRetries) 
        throws BDEngineParsingException {
    Exception lastException = null;
    
    for (int i = 0; i < maxRetries; i++) {
        try {
            return parser.parseFromFile(filePath);
        } catch (BDEngineParsingException e) {
            lastException = e;
            logger.warning("Parse attempt " + (i + 1) + " failed: " + e.getMessage());
            
            if (i < maxRetries - 1) {
                try {
                    Thread.sleep(1000); // Wait before retry
                } catch (InterruptedException ie) {
                    Thread.currentThread().interrupt();
                    break;
                }
            }
        }
    }
    
    throw new BDEngineParsingException("Failed after " + maxRetries + " attempts", 
                                      lastException);
}
```

## Input Validation

### File Path Validation

```java
public boolean isValidFilePath(String filePath) {
    if (filePath == null || filePath.trim().isEmpty()) {
        return false;
    }
    
    try {
        Path path = Paths.get(filePath);
        return Files.exists(path) && Files.isReadable(path);
    } catch (InvalidPathException e) {
        return false;
    }
}

// Usage
if (!isValidFilePath(filePath)) {
    throw new IllegalArgumentException("Invalid or unreadable file path: " + filePath);
}
```

### Content Validation

```java
public boolean isValidJsonContent(String jsonString) {
    if (jsonString == null || jsonString.trim().isEmpty()) {
        return false;
    }
    
    try {
        JsonParser.parseString(jsonString);
        return true;
    } catch (JsonSyntaxException e) {
        return false;
    }
}
```

### .bdengine Format Validation

```java
public boolean isValidBase64(String base64String) {
    if (base64String == null || base64String.trim().isEmpty()) {
        return false;
    }
    
    try {
        Base64.getDecoder().decode(base64String);
        return true;
    } catch (IllegalArgumentException e) {
        return false;
    }
}
```

## Testing Error Scenarios

```java
@Test(expected = IllegalArgumentException.class)
public void testNullFilePath() throws BDEngineParsingException {
    parser.parseFromFile(null);
}

@Test(expected = BDEngineParsingException.class) 
public void testInvalidJsonSyntax() throws BDEngineParsingException {
    parser.parseJsonString("{ invalid json }");
}

@Test
public void testGracefulErrorHandling() {
    try {
        parser.parseFromFile("non_existent.json");
        fail("Expected BDEngineParsingException");
    } catch (BDEngineParsingException e) {
        assertTrue(e.getMessage().contains("Invalid file path"));
    }
}
```
