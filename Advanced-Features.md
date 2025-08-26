# Advanced Features

This guide covers advanced features and usage patterns of BDEngineParser.

## World Transform Calculation

BDEngineParser automatically calculates world transforms for elements when using non-raw parsing methods.

### Understanding Transforms

World transforms represent the final position, rotation, and scale of elements in 3D space, taking into account all parent transformations in the hierarchy.

```java
// Parse with automatic transform calculation
List<ProjectElement> elements = parser.parseFromFile("project.json");

for (ProjectElement element : elements) {
    Matrix4f worldTransform = element.getWorldTransform();
    if (worldTransform != null) {
        // Extract transformation components
        Vector3f translation = new Vector3f();
        Quaternionf rotation = new Quaternionf();
        Vector3f scale = new Vector3f();
        
        worldTransform.getTranslation(translation);
        worldTransform.getUnnormalizedRotation(rotation);
        worldTransform.getScale(scale);
        
        System.out.println("Position: " + translation);
        System.out.println("Rotation: " + rotation);
        System.out.println("Scale: " + scale);
    }
}
```

### Manual Transform Calculation

You can control when transforms are calculated:

```java
// Parse without transforms for better performance
List<ProjectElement> elements = parser.parseFromFileRaw("large_project.json");

// Do other processing...

// Calculate transforms when needed
parser.calculateWorldTransformsForElements(elements);
```

### Custom Transform Matrices

Create custom rotation matrices for advanced transformations:

```java
// Rotate around X-axis by 45 degrees
Matrix4f xRotation = parser.createAxisAngleRotationMatrix(
    1.0f, 0.0f, 0.0f, (float)Math.toRadians(45)
);

// Rotate around custom axis
Vector3f customAxis = new Vector3f(1, 1, 0).normalize();
Matrix4f customRotation = parser.createAxisAngleRotationMatrix(
    customAxis, (float)Math.toRadians(30)
);

// Combine with world transforms
for (ProjectElement element : elements) {
    Matrix4f worldTransform = element.getWorldTransform();
    if (worldTransform != null) {
        Matrix4f combined = new Matrix4f(worldTransform).mul(customRotation);
        // Use combined transform for rendering
    }
}
```

## Performance Optimization

### Large File Handling

For large BDEngine projects, use appropriate parsing strategies:

```java
// For very large files, prefer raw parsing
List<ProjectElement> elements = parser.parseFromFileRaw("huge_project.json");

// Process elements in chunks
int chunkSize = 1000;
List<List<ProjectElement>> chunks = partition(elements, chunkSize);

for (List<ProjectElement> chunk : chunks) {
    // Process chunk
    processChunk(chunk);
    
    // Calculate transforms only when needed
    parser.calculateWorldTransformsForElements(chunk);
}

// Utility method to partition list
private <T> List<List<T>> partition(List<T> list, int chunkSize) {
    List<List<T>> partitions = new ArrayList<>();
    for (int i = 0; i < list.size(); i += chunkSize) {
        partitions.add(list.subList(i, Math.min(i + chunkSize, list.size())));
    }
    return partitions;
}
```

### Memory Management

```java
// Process elements and clear references to help GC
List<ProjectElement> elements = parser.parseFromFile("project.json");

processElements(elements);

// Clear world transforms if no longer needed
for (ProjectElement element : elements) {
    element.setWorldTransform(null);
}

// Suggest garbage collection for large datasets
System.gc();
```

### Streaming Processing

For very large projects, consider streaming approaches:

```java
public void processLargeProject(String filePath) {
    try {
        List<ProjectElement> rootElements = parser.parseFromFileRaw(filePath);
        
        // Process in breadth-first manner to control memory usage
        Queue<ProjectElement> processingQueue = new LinkedList<>(rootElements);
        
        while (!processingQueue.isEmpty()) {
            ProjectElement element = processingQueue.poll();
            
            // Process current element
            processElement(element);
            
            // Add children to queue (optional: limit queue size)
            if (element.getChildren() != null) {
                processingQueue.addAll(element.getChildren());
            }
        }
    } catch (BDEngineParsingException e) {
        handleError(e);
    }
}
```

## Custom Gson Configuration

Configure Gson for specific parsing needs:

```java
// Custom Gson with specific settings
Gson customGson = new GsonBuilder()
    .setPrettyPrinting()
    .serializeNulls()
    .setDateFormat("yyyy-MM-dd HH:mm:ss")
    .registerTypeAdapter(Double.class, new DoubleSerializer())
    .create();

BDEngineParser customParser = new BDEngineParser(customGson);

// Custom double serializer example
private static class DoubleSerializer implements JsonSerializer<Double> {
    @Override
    public JsonElement serialize(Double src, Type typeOfSrc, 
                               JsonSerializationContext context) {
        if (src.isNaN() || src.isInfinite()) {
            return new JsonPrimitive(0.0);
        }
        return new JsonPrimitive(src);
    }
}
```

## Advanced Element Processing

### Element Statistics

```java
public class ProjectStatistics {
    private int totalElements = 0;
    private int itemDisplayCount = 0;
    private int blockDisplayCount = 0;
    private int textDisplayCount = 0;
    private int collectionCount = 0;
    private int maxDepth = 0;
    
    public ProjectStatistics analyze(List<ProjectElement> elements) {
        for (ProjectElement element : elements) {
            analyzeElementRecursive(element, 0);
        }
        return this;
    }
    
    private void analyzeElementRecursive(ProjectElement element, int depth) {
        totalElements++;
        maxDepth = Math.max(maxDepth, depth);
        
        if (Boolean.TRUE.equals(element.getIsItemDisplay())) itemDisplayCount++;
        if (Boolean.TRUE.equals(element.getIsBlockDisplay())) blockDisplayCount++;
        if (Boolean.TRUE.equals(element.getIsTextDisplay())) textDisplayCount++;
        if (Boolean.TRUE.equals(element.getIsCollection())) collectionCount++;
        
        if (element.getChildren() != null) {
            for (ProjectElement child : element.getChildren()) {
                analyzeElementRecursive(child, depth + 1);
            }
        }
    }
    
    // Getters...
}

// Usage
ProjectStatistics stats = new ProjectStatistics().analyze(elements);
System.out.println("Total elements: " + stats.getTotalElements());
System.out.println("Max depth: " + stats.getMaxDepth());
```

### Element Filtering and Search

```java
public class ElementFinder {
    
    // Find elements by predicate
    public List<ProjectElement> findElements(List<ProjectElement> elements, 
                                           Predicate<ProjectElement> predicate) {
        List<ProjectElement> results = new ArrayList<>();
        findElementsRecursive(elements, predicate, results);
        return results;
    }
    
    private void findElementsRecursive(List<ProjectElement> elements,
                                     Predicate<ProjectElement> predicate,
                                     List<ProjectElement> results) {
        for (ProjectElement element : elements) {
            if (predicate.test(element)) {
                results.add(element);
            }
            
            if (element.getChildren() != null) {
                findElementsRecursive(element.getChildren(), predicate, results);
            }
        }
    }
    
    // Find elements with specific texture
    public List<ProjectElement> findElementsWithTexture(List<ProjectElement> elements,
                                                       String texture) {
        return findElements(elements, element -> 
            element.getTextureValueList() != null && 
            element.getTextureValueList().contains(texture)
        );
    }
    
    // Find all leaf elements (no children)
    public List<ProjectElement> findLeafElements(List<ProjectElement> elements) {
        return findElements(elements, element ->
            element.getChildren() == null || element.getChildren().isEmpty()
        );
    }
}
```

### Transform Analysis

```java
public class TransformAnalyzer {
    
    public void analyzeTransforms(List<ProjectElement> elements) {
        for (ProjectElement element : elements) {
            analyzeElementTransform(element);
        }
    }
    
    private void analyzeElementTransform(ProjectElement element) {
        Matrix4f worldTransform = element.getWorldTransform();
        if (worldTransform == null) return;
        
        // Extract position
        Vector3f position = new Vector3f();
        worldTransform.getTranslation(position);
        
        // Check if element is far from origin
        float distance = position.length();
        if (distance > 1000.0f) {
            System.out.println("Element " + element.getName() + 
                             " is far from origin: " + distance);
        }
        
        // Extract scale
        Vector3f scale = new Vector3f();
        worldTransform.getScale(scale);
        
        // Check for unusual scaling
        if (scale.x < 0.01f || scale.y < 0.01f || scale.z < 0.01f) {
            System.out.println("Element " + element.getName() + 
                             " has very small scale: " + scale);
        }
        
        if (scale.x > 100.0f || scale.y > 100.0f || scale.z > 100.0f) {
            System.out.println("Element " + element.getName() + 
                             " has very large scale: " + scale);
        }
    }
}
```

## File Format Detection

```java
public enum FileFormat {
    JSON, BDENGINE, UNKNOWN
}

public FileFormat detectFileFormat(String content) {
    if (content == null || content.trim().isEmpty()) {
        return FileFormat.UNKNOWN;
    }
    
    String trimmed = content.trim();
    
    // Check if it's JSON
    if (trimmed.startsWith("[") || trimmed.startsWith("{")) {
        return FileFormat.JSON;
    }
    
    // Check if it's base64 (simple heuristic)
    if (trimmed.matches("^[A-Za-z0-9+/]*={0,2}$") && trimmed.length() % 4 == 0) {
        return FileFormat.BDENGINE;
    }
    
    return FileFormat.UNKNOWN;
}

// Usage
public List<ProjectElement> parseAnyFormat(String filePath) 
        throws BDEngineParsingException, IOException {
    String content = Files.readString(Paths.get(filePath));
    FileFormat format = detectFileFormat(content);
    
    switch (format) {
        case JSON:
            return parser.parseFromFile(filePath);
        case BDENGINE:
            return parser.parseBDEngineFile(filePath);
        default:
            throw new BDEngineParsingException("Unknown file format");
    }
}
```

## Concurrent Processing

```java
import java.util.concurrent.*;

public class ConcurrentProcessor {
    
    private final ExecutorService executor = Executors.newFixedThreadPool(4);
    
    public CompletableFuture<List<ProjectElement>> parseAsync(String filePath) {
        return CompletableFuture.supplyAsync(() -> {
            try {
                return parser.parseFromFile(filePath);
            } catch (BDEngineParsingException e) {
                throw new RuntimeException(e);
            }
        }, executor);
    }
    
    public void processMultipleFiles(List<String> filePaths) {
        List<CompletableFuture<List<ProjectElement>>> futures = filePaths.stream()
            .map(this::parseAsync)
            .collect(Collectors.toList());
        
        CompletableFuture<Void> allOf = CompletableFuture.allOf(
            futures.toArray(new CompletableFuture[0])
        );
        
        allOf.thenRun(() -> {
            System.out.println("All files processed");
            // Process results
            futures.forEach(future -> {
                try {
                    List<ProjectElement> elements = future.get();
                    System.out.println("Processed " + elements.size() + " elements");
                } catch (Exception e) {
                    System.err.println("Error processing file: " + e.getMessage());
                }
            });
        });
    }
    
    public void shutdown() {
        executor.shutdown();
    }
}
```
