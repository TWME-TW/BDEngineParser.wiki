# FAQ

Frequently Asked Questions about BDEngineParser.

## General Questions

### Q: What is BDEngineParser?

**A:** BDEngineParser is a Java library for parsing BDEngine project files into Java objects. It supports both traditional JSON format and the native .bdengine format (base64-encoded, gzip-compressed).

### Q: What file formats are supported?

**A:** BDEngineParser supports:
- JSON-formatted BDEngine project files
- Native .bdengine files (base64-encoded, gzip-compressed format)
- Input from files, input streams, and direct strings

### Q: What are the system requirements?

**A:** 
- Java 17 or higher
- Gson 2.13.1 or higher
- JOML 1.10.8 or higher

## Installation and Setup

### Q: How do I add BDEngineParser to my Maven project?

**A:** Add the repository and dependency to your `pom.xml`:

```xml
<repository>
  <id>twme-repo</id>
  <name>TWME Repository</name>
  <url>https://repo.twme.dev/releases</url>
</repository>

<dependency>
    <groupId>dev.twme</groupId>
    <artifactId>BDEngineParser</artifactId>
    <version>2.2.1</version>
</dependency>
```

### Q: Can I use BDEngineParser with Gradle?

**A:** Yes, add to your `build.gradle`:

```gradle
repositories {
    maven {
        url 'https://repo.twme.dev/releases'
    }
}

dependencies {
    implementation 'dev.twme:BDEngineParser:2.2.1'
}
```

## Usage Questions

### Q: What's the difference between raw parsing and regular parsing?

**A:** 
- **Regular parsing** (`parseFromFile()`) parses the file AND calculates world transforms for all elements
- **Raw parsing** (`parseFromFileRaw()`) only parses the file without calculating transforms, which is faster for large files

### Q: When should I use raw parsing?

**A:** Use raw parsing when:
- You don't need world transform calculations
- You're working with very large files and need better performance
- You want to calculate transforms manually at a later time
- You're only interested in the element structure, not positioning

### Q: How do I handle very large BDEngine projects?

**A:** For large projects:
1. Use raw parsing methods for better performance
2. Process elements in chunks if needed
3. Calculate transforms only when necessary
4. Consider using streaming approaches for extremely large datasets

### Q: Can I customize the JSON parsing behavior?

**A:** Yes, you can provide a custom Gson instance:

```java
Gson customGson = new GsonBuilder()
    .setPrettyPrinting()
    .serializeNulls()
    .create();
    
BDEngineParser parser = new BDEngineParser(customGson);
```

## Error Handling

### Q: What exceptions can BDEngineParser throw?

**A:** The main exceptions are:
- `BDEngineParsingException` - For parsing-related errors (file not found, invalid JSON, etc.)
- `IllegalArgumentException` - For invalid method parameters (null paths, empty strings, etc.)

### Q: How do I handle parsing errors gracefully?

**A:** Use try-catch blocks with specific exception handling:

```java
try {
    List<ProjectElement> elements = parser.parseFromFile("project.json");
} catch (IllegalArgumentException e) {
    // Handle parameter validation errors
    System.err.println("Invalid parameter: " + e.getMessage());
} catch (BDEngineParsingException e) {
    // Handle parsing errors
    System.err.println("Parsing failed: " + e.getMessage());
}
```

### Q: What should I do if I get "Invalid JSON syntax" errors?

**A:** This usually means:
1. The file is corrupted or not a valid JSON file
2. The file might be a .bdengine file instead of JSON (try `parseBDEngineFile()`)
3. The file encoding is incorrect
4. The file contains invalid JSON characters

## File Format Questions

### Q: What's the difference between .json and .bdengine files?

**A:**
- **.json files** contain human-readable JSON data
- **.bdengine files** contain the same data but compressed (gzipped) and base64-encoded for efficiency

### Q: How can I convert between .json and .bdengine formats?

**A:** You can parse one format and save as the other:

```java
// JSON to .bdengine (conceptual - you'd need to implement compression)
List<ProjectElement> elements = parser.parseFromFile("project.json");
// ... compress and encode logic ...

// .bdengine to JSON
List<ProjectElement> elements = parser.parseBDEngineFile("project.bdengine");
Gson gson = new GsonBuilder().setPrettyPrinting().create();
String json = gson.toJson(elements);
```

### Q: Can I detect the file format automatically?

**A:** Yes, you can implement format detection:

```java
public boolean isBDEngineFormat(String content) {
    // Simple heuristic: base64 strings don't start with { or [
    return !content.trim().startsWith("{") && !content.trim().startsWith("[");
}
```

## Transform and Matrix Questions

### Q: What are world transforms?

**A:** World transforms are 4x4 matrices that represent the final position, rotation, and scale of elements in 3D space, taking into account all parent transformations in the hierarchy.

### Q: How do I extract position/rotation/scale from transforms?

**A:** Use JOML methods:

```java
Matrix4f transform = element.getWorldTransform();
Vector3f position = new Vector3f();
Quaternionf rotation = new Quaternionf();
Vector3f scale = new Vector3f();

transform.getTranslation(position);
transform.getUnnormalizedRotation(rotation);
transform.getScale(scale);
```

### Q: Can I create custom transformation matrices?

**A:** Yes, use the built-in utility methods:

```java
// Rotate around X-axis
Matrix4f rotation = parser.createAxisAngleRotationMatrix(1, 0, 0, Math.PI/4);

// Rotate around custom axis
Vector3f axis = new Vector3f(1, 1, 0).normalize();
Matrix4f customRotation = parser.createAxisAngleRotationMatrix(axis, Math.PI/6);
```

## Performance Questions

### Q: How can I improve parsing performance?

**A:**
1. Use raw parsing methods if you don't need transforms
2. Use appropriate data structures for your use case
3. Process elements in batches for very large datasets
4. Consider caching parsed results if parsing the same file multiple times

### Q: Is BDEngineParser thread-safe?

**A:** The BDEngineParser class itself is thread-safe for parsing operations, but the ProjectElement objects are not designed for concurrent modification. Create separate parser instances for concurrent parsing or synchronize access to shared ProjectElement objects.

### Q: How much memory does BDEngineParser use?

**A:** Memory usage depends on project size. For large projects:
- Each ProjectElement uses approximately 200-500 bytes (plus child references)
- Transform matrices add about 64 bytes per element
- Large projects with thousands of elements may use several MB of memory

## Advanced Usage

### Q: How do I traverse the element hierarchy?

**A:** Use recursive traversal:

```java
public void processElement(ProjectElement element) {
    // Process current element
    System.out.println(element.getName());
    
    // Process children
    if (element.getChildren() != null) {
        for (ProjectElement child : element.getChildren()) {
            processElement(child);
        }
    }
}
```

### Q: How do I find specific elements in the hierarchy?

**A:** Use filtering methods:

```java
public List<ProjectElement> findElementsByName(List<ProjectElement> elements, String name) {
    return elements.stream()
        .filter(e -> name.equals(e.getName()))
        .collect(Collectors.toList());
}
```

### Q: Can I modify parsed elements?

**A:** Yes, ProjectElement objects are mutable and can be modified after parsing:

```java
element.setName("new_name");
element.setIsCollection(true);
element.setWorldTransform(newTransform);
```

## Troubleshooting

### Q: Why am I getting null world transforms?

**A:** World transforms are null when:
1. You used raw parsing methods (which don't calculate transforms)
2. The element doesn't have transform data in the source file
3. An error occurred during transform calculation

### Q: The parser seems slow for large files. What can I do?

**A:**
1. Use raw parsing if you don't need transforms immediately
2. Process elements incrementally instead of all at once
3. Check if you're doing unnecessary work in your processing code
4. Consider using parallel processing for independent operations

### Q: I'm getting "Out of Memory" errors. How do I fix this?

**A:**
1. Increase JVM heap size with `-Xmx` parameter
2. Use streaming/chunked processing for very large files
3. Clear references to processed elements when no longer needed
4. Use raw parsing to avoid transform calculation overhead

### Q: How do I report bugs or request features?

**A:** Please visit the [GitHub Issues](https://github.com/TWME-TW/BDEngineParser/issues) page to report bugs or request new features.
