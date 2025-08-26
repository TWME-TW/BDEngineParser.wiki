# Quick Start

This guide will help you get started with BDEngineParser quickly and efficiently.

## Installation

### Maven

Add the repository to your `pom.xml`:

```xml
<repository>
  <id>twme-repo</id>
  <name>TWME Repository</name>
  <url>https://repo.twme.dev/releases</url>
</repository>
```

Then add the dependency:

```xml
<dependency>
    <groupId>dev.twme</groupId>
    <artifactId>BDEngineParser</artifactId>
    <version>2.2.1</version>
</dependency>
```

## Basic Usage

### 1. Create Parser Instance

```java
import dev.twme.bdengineparser.BDEngineParser;

// Using default settings
BDEngineParser parser = new BDEngineParser();

// Or use custom Gson instance
Gson customGson = new GsonBuilder()
    .setPrettyPrinting()
    .create();
BDEngineParser customParser = new BDEngineParser(customGson);
```

### 2. Parse JSON Files

```java
import dev.twme.bdengineparser.model.ProjectElement;
import dev.twme.bdengineparser.exception.BDEngineParsingException;
import java.util.List;

try {
    // Parse JSON file with automatic world transform calculation
    List<ProjectElement> elements = parser.parseFromFile("path/to/project.json");
    
    // Process elements
    for (ProjectElement element : elements) {
        System.out.println("Element name: " + element.getName());
        System.out.println("World transform: " + element.getWorldTransform());
    }
} catch (BDEngineParsingException e) {
    System.err.println("Parsing error: " + e.getMessage());
}
```

### 3. Parse .bdengine Files

```java
try {
    // Parse native .bdengine file
    List<ProjectElement> elements = parser.parseBDEngineFile("path/to/project.bdengine");
    
    // Get total element count
    int totalElements = parser.getTotalElementCount(elements);
    System.out.println("Total elements: " + totalElements);
    
} catch (BDEngineParsingException e) {
    System.err.println("Error parsing .bdengine file: " + e.getMessage());
}
```

### 4. Parse from Strings

```java
// Parse from JSON string
String jsonString = "[{\"name\":\"example\", \"transforms\":[...]}]";
List<ProjectElement> fromJson = parser.parseJsonString(jsonString);

// Parse from Base64-encoded .bdengine string
String base64String = "H4sIAAAAAAAAA..."; // Your base64 data
List<ProjectElement> fromBDEngine = parser.parseBDEngineString(base64String);
```

## Raw Parsing (Without Transform Calculation)

If you don't need world transform calculation, you can use raw parsing methods for better performance:

```java
// Raw parsing without world transform calculation
List<ProjectElement> rawElements = parser.parseFromFileRaw("path/to/project.json");
List<ProjectElement> rawBDElements = parser.parseBDEngineFileRaw("path/to/project.bdengine");

// Calculate transforms manually later (if needed)
parser.calculateWorldTransformsForElements(rawElements);
```

## Error Handling

All parsing methods can throw `BDEngineParsingException`:

```java
try {
    List<ProjectElement> elements = parser.parseFromFile("project.json");
} catch (BDEngineParsingException e) {
    // Handle various error cases
    if (e.getMessage().contains("Invalid file path")) {
        System.err.println("File path is invalid");
    } else if (e.getMessage().contains("Error reading file")) {
        System.err.println("File reading error");
    } else {
        System.err.println("Parsing error: " + e.getMessage());
    }
    e.printStackTrace();
}
```

## Accessing Element Properties

```java
for (ProjectElement element : elements) {
    // Basic properties
    System.out.println("Name: " + element.getName());
    System.out.println("Is Collection: " + element.getIsCollection());
    
    // Display types
    if (Boolean.TRUE.equals(element.getIsItemDisplay())) {
        System.out.println("This is an item display element");
    }
    if (Boolean.TRUE.equals(element.getIsBlockDisplay())) {
        System.out.println("This is a block display element");
    }
    if (Boolean.TRUE.equals(element.getIsTextDisplay())) {
        System.out.println("This is a text display element");
    }
    
    // Children
    if (element.getChildren() != null && !element.getChildren().isEmpty()) {
        System.out.println("Children count: " + element.getChildren().size());
    }
    
    // Transform information
    if (element.getWorldTransform() != null) {
        System.out.println("World transform calculated");
    }
}
```

## Input Stream Usage

```java
// Parse from FileInputStream
try (FileInputStream fis = new FileInputStream("project.json")) {
    List<ProjectElement> elements = parser.parseFromInputStream(fis);
    System.out.println("Parsed from input stream");
} catch (IOException | BDEngineParsingException e) {
    System.err.println("Error: " + e.getMessage());
}

// Parse .bdengine from InputStream
try (FileInputStream fis = new FileInputStream("project.bdengine")) {
    List<ProjectElement> elements = parser.parseBDEngineInputStream(fis);
    System.out.println("Parsed .bdengine from input stream");
} catch (IOException | BDEngineParsingException e) {
    System.err.println("Error: " + e.getMessage());
}
```

## Next Steps

- Check out the [API Reference](API-Reference) for all available methods
- Explore [Model Classes](Model-Classes) to understand data structures
- See [Advanced Features](Advanced-Features) for advanced usage patterns
- Browse [Examples](Examples) for more real-world use cases
