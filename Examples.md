# Examples

This page provides practical examples of using BDEngineParser in real-world scenarios.

## Basic Examples

### Simple File Parsing

```java
import dev.twme.bdengineparser.BDEngineParser;
import dev.twme.bdengineparser.model.ProjectElement;
import dev.twme.bdengineparser.exception.BDEngineParsingException;
import java.util.List;

public class BasicParsingExample {
    public static void main(String[] args) {
        BDEngineParser parser = new BDEngineParser();
        
        try {
            // Parse a JSON project file
            List<ProjectElement> elements = parser.parseFromFile("example.json");
            
            System.out.println("Successfully parsed " + elements.size() + " root elements");
            System.out.println("Total elements: " + parser.getTotalElementCount(elements));
            
            // Print basic information about each root element
            for (ProjectElement element : elements) {
                printElementInfo(element);
            }
        } catch (BDEngineParsingException e) {
            System.err.println("Failed to parse file: " + e.getMessage());
        }
    }
    
    private static void printElementInfo(ProjectElement element) {
        System.out.println("Element: " + element.getName());
        System.out.println("  Collection: " + element.getIsCollection());
        System.out.println("  Item Display: " + element.getIsItemDisplay());
        System.out.println("  Block Display: " + element.getIsBlockDisplay());
        System.out.println("  Text Display: " + element.getIsTextDisplay());
        System.out.println("  Children: " + 
            (element.getChildren() != null ? element.getChildren().size() : 0));
        System.out.println();
    }
}
```

### Parsing .bdengine Files

```java
public class BDEngineFileExample {
    public static void main(String[] args) {
        BDEngineParser parser = new BDEngineParser();
        
        try {
            // Parse native .bdengine file
            List<ProjectElement> elements = parser.parseBDEngineFile("project.bdengine");
            
            System.out.println("Parsed .bdengine file successfully");
            System.out.println("Root elements: " + elements.size());
            
            // Process elements
            processElements(elements, "");
            
        } catch (BDEngineParsingException e) {
            System.err.println("Error parsing .bdengine file: " + e.getMessage());
            e.printStackTrace();
        }
    }
    
    private static void processElements(List<ProjectElement> elements, String indent) {
        for (ProjectElement element : elements) {
            System.out.println(indent + "- " + element.getName());
            
            if (element.getChildren() != null && !element.getChildren().isEmpty()) {
                processElements(element.getChildren(), indent + "  ");
            }
        }
    }
}
```

## Advanced Examples

### Project Structure Analyzer

```java
import org.joml.Matrix4f;
import org.joml.Vector3f;
import java.util.*;

public class ProjectAnalyzer {
    private final BDEngineParser parser = new BDEngineParser();
    
    public static void main(String[] args) {
        ProjectAnalyzer analyzer = new ProjectAnalyzer();
        analyzer.analyzeProject("complex_project.json");
    }
    
    public void analyzeProject(String filePath) {
        try {
            List<ProjectElement> elements = parser.parseFromFile(filePath);
            
            // Generate comprehensive analysis
            ProjectReport report = generateReport(elements);
            
            // Print analysis results
            printReport(report);
            
            // Analyze spatial distribution
            analyzeSpatialDistribution(elements);
            
        } catch (BDEngineParsingException e) {
            System.err.println("Analysis failed: " + e.getMessage());
        }
    }
    
    private ProjectReport generateReport(List<ProjectElement> elements) {
        ProjectReport report = new ProjectReport();
        analyzeElementsRecursive(elements, report, 0);
        return report;
    }
    
    private void analyzeElementsRecursive(List<ProjectElement> elements, 
                                        ProjectReport report, int depth) {
        for (ProjectElement element : elements) {
            report.totalElements++;
            report.maxDepth = Math.max(report.maxDepth, depth);
            
            // Count by type
            if (Boolean.TRUE.equals(element.getIsCollection())) {
                report.collectionCount++;
            }
            if (Boolean.TRUE.equals(element.getIsItemDisplay())) {
                report.itemDisplayCount++;
            }
            if (Boolean.TRUE.equals(element.getIsBlockDisplay())) {
                report.blockDisplayCount++;
            }
            if (Boolean.TRUE.equals(element.getIsTextDisplay())) {
                report.textDisplayCount++;
            }
            
            // Analyze textures
            if (element.getTextureValueList() != null) {
                report.textureCount += element.getTextureValueList().size();
                report.uniqueTextures.addAll(element.getTextureValueList());
            }
            
            // Count elements with NBT data
            if (element.getNbt() != null && !element.getNbt().trim().isEmpty()) {
                report.nbtElementCount++;
            }
            
            // Recursively analyze children
            if (element.getChildren() != null) {
                analyzeElementsRecursive(element.getChildren(), report, depth + 1);
            }
        }
    }
    
    private void analyzeSpatialDistribution(List<ProjectElement> elements) {
        List<Vector3f> positions = new ArrayList<>();
        
        extractPositions(elements, positions);
        
        if (positions.isEmpty()) {
            System.out.println("No position data available for spatial analysis");
            return;
        }
        
        // Calculate bounds
        Vector3f min = new Vector3f(Float.MAX_VALUE);
        Vector3f max = new Vector3f(Float.MIN_VALUE);
        
        for (Vector3f pos : positions) {
            min.min(pos);
            max.max(pos);
        }
        
        Vector3f size = new Vector3f(max).sub(min);
        
        System.out.println("Spatial Analysis:");
        System.out.println("  Elements with positions: " + positions.size());
        System.out.println("  Bounding box min: " + min);
        System.out.println("  Bounding box max: " + max);
        System.out.println("  Project dimensions: " + size);
        System.out.println("  Project volume: " + (size.x * size.y * size.z));
    }
    
    private void extractPositions(List<ProjectElement> elements, List<Vector3f> positions) {
        for (ProjectElement element : elements) {
            Matrix4f transform = element.getWorldTransform();
            if (transform != null) {
                Vector3f position = new Vector3f();
                transform.getTranslation(position);
                positions.add(position);
            }
            
            if (element.getChildren() != null) {
                extractPositions(element.getChildren(), positions);
            }
        }
    }
    
    private void printReport(ProjectReport report) {
        System.out.println("=== Project Analysis Report ===");
        System.out.println("Total Elements: " + report.totalElements);
        System.out.println("Maximum Depth: " + report.maxDepth);
        System.out.println();
        
        System.out.println("Element Types:");
        System.out.println("  Collections: " + report.collectionCount);
        System.out.println("  Item Displays: " + report.itemDisplayCount);
        System.out.println("  Block Displays: " + report.blockDisplayCount);
        System.out.println("  Text Displays: " + report.textDisplayCount);
        System.out.println();
        
        System.out.println("Content Statistics:");
        System.out.println("  Elements with NBT: " + report.nbtElementCount);
        System.out.println("  Total texture references: " + report.textureCount);
        System.out.println("  Unique textures: " + report.uniqueTextures.size());
        System.out.println();
    }
    
    private static class ProjectReport {
        int totalElements = 0;
        int maxDepth = 0;
        int collectionCount = 0;
        int itemDisplayCount = 0;
        int blockDisplayCount = 0;
        int textDisplayCount = 0;
        int nbtElementCount = 0;
        int textureCount = 0;
        Set<String> uniqueTextures = new HashSet<>();
    }
}
```

### Element Search and Filter

```java
import java.util.function.Predicate;
import java.util.stream.Collectors;

public class ElementSearchExample {
    private final BDEngineParser parser = new BDEngineParser();
    
    public static void main(String[] args) {
        ElementSearchExample example = new ElementSearchExample();
        example.demonstrateSearch("project.json");
    }
    
    public void demonstrateSearch(String filePath) {
        try {
            List<ProjectElement> elements = parser.parseFromFile(filePath);
            
            // Find all collections
            List<ProjectElement> collections = findElements(elements, 
                e -> Boolean.TRUE.equals(e.getIsCollection()));
            System.out.println("Found " + collections.size() + " collections");
            
            // Find elements with specific name pattern
            List<ProjectElement> fences = findElementsByNamePattern(elements, "fence");
            System.out.println("Found " + fences.size() + " fence elements");
            
            // Find all leaf elements (no children)
            List<ProjectElement> leaves = findElements(elements,
                e -> e.getChildren() == null || e.getChildren().isEmpty());
            System.out.println("Found " + leaves.size() + " leaf elements");
            
            // Find elements with texture data
            List<ProjectElement> textured = findElements(elements,
                e -> e.getTextureValueList() != null && !e.getTextureValueList().isEmpty());
            System.out.println("Found " + textured.size() + " textured elements");
            
            // Complex search: item displays with NBT data
            List<ProjectElement> itemsWithNBT = findElements(elements,
                e -> Boolean.TRUE.equals(e.getIsItemDisplay()) && 
                     e.getNbt() != null && !e.getNbt().trim().isEmpty());
            System.out.println("Found " + itemsWithNBT.size() + " items with NBT data");
            
            // Search by position (requires world transforms)
            List<ProjectElement> nearOrigin = findElementsNearPosition(elements, 
                new Vector3f(0, 0, 0), 10.0f);
            System.out.println("Found " + nearOrigin.size() + " elements near origin");
            
        } catch (BDEngineParsingException e) {
            System.err.println("Search failed: " + e.getMessage());
        }
    }
    
    private List<ProjectElement> findElements(List<ProjectElement> elements, 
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
    
    private List<ProjectElement> findElementsByNamePattern(List<ProjectElement> elements, 
                                                         String pattern) {
        return findElements(elements, 
            e -> e.getName() != null && e.getName().toLowerCase().contains(pattern.toLowerCase()));
    }
    
    private List<ProjectElement> findElementsNearPosition(List<ProjectElement> elements,
                                                        Vector3f targetPos, float radius) {
        return findElements(elements, e -> {
            Matrix4f transform = e.getWorldTransform();
            if (transform == null) return false;
            
            Vector3f pos = new Vector3f();
            transform.getTranslation(pos);
            
            return pos.distance(targetPos) <= radius;
        });
    }
}
```

### Transform Manipulation

```java
import org.joml.*;

public class TransformExample {
    private final BDEngineParser parser = new BDEngineParser();
    
    public static void main(String[] args) {
        TransformExample example = new TransformExample();
        example.demonstrateTransforms("project.json");
    }
    
    public void demonstrateTransforms(String filePath) {
        try {
            List<ProjectElement> elements = parser.parseFromFile(filePath);
            
            // Analyze transforms
            analyzeTransforms(elements);
            
            // Apply additional transformations
            applyGlobalTransformation(elements);
            
            // Create custom rotation matrices
            demonstrateCustomRotations();
            
        } catch (BDEngineParsingException e) {
            System.err.println("Transform demo failed: " + e.getMessage());
        }
    }
    
    private void analyzeTransforms(List<ProjectElement> elements) {
        System.out.println("=== Transform Analysis ===");
        
        for (ProjectElement element : elements) {
            analyzeElementTransform(element, "");
        }
    }
    
    private void analyzeElementTransform(ProjectElement element, String indent) {
        Matrix4f transform = element.getWorldTransform();
        
        if (transform != null) {
            Vector3f translation = new Vector3f();
            Quaternionf rotation = new Quaternionf();
            Vector3f scale = new Vector3f();
            
            transform.getTranslation(translation);
            transform.getUnnormalizedRotation(rotation);
            transform.getScale(scale);
            
            System.out.println(indent + element.getName() + ":");
            System.out.println(indent + "  Position: " + formatVector(translation));
            System.out.println(indent + "  Rotation: " + formatQuaternion(rotation));
            System.out.println(indent + "  Scale: " + formatVector(scale));
        }
        
        if (element.getChildren() != null) {
            for (ProjectElement child : element.getChildren()) {
                analyzeElementTransform(child, indent + "  ");
            }
        }
    }
    
    private void applyGlobalTransformation(List<ProjectElement> elements) {
        System.out.println("=== Applying Global Transformation ===");
        
        // Create a global transformation (rotate 45 degrees around Y-axis)
        Matrix4f globalTransform = new Matrix4f()
            .rotateY((float)Math.toRadians(45))
            .translate(10, 0, 10);
        
        for (ProjectElement element : elements) {
            applyTransformRecursive(element, globalTransform);
        }
        
        System.out.println("Global transformation applied");
    }
    
    private void applyTransformRecursive(ProjectElement element, Matrix4f transform) {
        Matrix4f worldTransform = element.getWorldTransform();
        if (worldTransform != null) {
            Matrix4f newTransform = new Matrix4f(transform).mul(worldTransform);
            element.setWorldTransform(newTransform);
        }
        
        if (element.getChildren() != null) {
            for (ProjectElement child : element.getChildren()) {
                applyTransformRecursive(child, transform);
            }
        }
    }
    
    private void demonstrateCustomRotations() {
        System.out.println("=== Custom Rotation Matrices ===");
        
        // X-axis rotation (90 degrees)
        Matrix4f xRotation = parser.createAxisAngleRotationMatrix(
            1.0f, 0.0f, 0.0f, (float)Math.toRadians(90)
        );
        System.out.println("X-axis 90° rotation created");
        
        // Y-axis rotation (45 degrees)
        Vector3f yAxis = new Vector3f(0, 1, 0);
        Matrix4f yRotation = parser.createAxisAngleRotationMatrix(
            yAxis, (float)Math.toRadians(45)
        );
        System.out.println("Y-axis 45° rotation created");
        
        // Diagonal axis rotation
        Vector3f diagonalAxis = new Vector3f(1, 1, 1).normalize();
        Matrix4f diagonalRotation = parser.createAxisAngleRotationMatrix(
            diagonalAxis, (float)Math.toRadians(30)
        );
        System.out.println("Diagonal axis 30° rotation created");
        
        // Combine rotations
        Matrix4f combined = new Matrix4f()
            .mul(xRotation)
            .mul(yRotation)
            .mul(diagonalRotation);
        
        System.out.println("Combined rotation matrix created");
        
        // Extract final rotation
        Quaternionf finalRotation = new Quaternionf();
        combined.getUnnormalizedRotation(finalRotation);
        System.out.println("Final rotation: " + formatQuaternion(finalRotation));
    }
    
    private String formatVector(Vector3f v) {
        return String.format("(%.2f, %.2f, %.2f)", v.x, v.y, v.z);
    }
    
    private String formatQuaternion(Quaternionf q) {
        return String.format("(%.3f, %.3f, %.3f, %.3f)", q.x, q.y, q.z, q.w);
    }
}
```

## Utility Examples

### File Format Converter

```java
import java.io.*;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.Base64;
import java.util.zip.GZIPOutputStream;

public class FormatConverter {
    private final BDEngineParser parser = new BDEngineParser();
    
    public static void main(String[] args) {
        FormatConverter converter = new FormatConverter();
        
        // Convert JSON to .bdengine
        converter.jsonToBDEngine("project.json", "project.bdengine");
        
        // Convert .bdengine to JSON
        converter.bdEngineToJson("project.bdengine", "project_converted.json");
    }
    
    public void jsonToBDEngine(String jsonPath, String bdEnginePath) {
        try {
            // Read JSON file
            String jsonContent = Files.readString(Paths.get(jsonPath));
            
            // Compress and encode
            byte[] compressed = compressString(jsonContent);
            String base64 = Base64.getEncoder().encodeToString(compressed);
            
            // Write to .bdengine file
            Files.writeString(Paths.get(bdEnginePath), base64);
            
            System.out.println("Converted " + jsonPath + " to " + bdEnginePath);
            
        } catch (Exception e) {
            System.err.println("Conversion failed: " + e.getMessage());
        }
    }
    
    public void bdEngineToJson(String bdEnginePath, String jsonPath) {
        try {
            // Parse .bdengine file
            List<ProjectElement> elements = parser.parseBDEngineFileRaw(bdEnginePath);
            
            // Convert back to JSON (using Gson)
            Gson gson = new GsonBuilder().setPrettyPrinting().create();
            String jsonContent = gson.toJson(elements);
            
            // Write JSON file
            Files.writeString(Paths.get(jsonPath), jsonContent);
            
            System.out.println("Converted " + bdEnginePath + " to " + jsonPath);
            
        } catch (Exception e) {
            System.err.println("Conversion failed: " + e.getMessage());
        }
    }
    
    private byte[] compressString(String input) throws IOException {
        ByteArrayOutputStream baos = new ByteArrayOutputStream();
        try (GZIPOutputStream gzipOut = new GZIPOutputStream(baos)) {
            gzipOut.write(input.getBytes(StandardCharsets.UTF_8));
        }
        return baos.toByteArray();
    }
}
```

### Performance Benchmark

```java
public class PerformanceBenchmark {
    private final BDEngineParser parser = new BDEngineParser();
    
    public static void main(String[] args) {
        PerformanceBenchmark benchmark = new PerformanceBenchmark();
        benchmark.runBenchmark("large_project.json");
    }
    
    public void runBenchmark(String filePath) {
        System.out.println("=== Performance Benchmark ===");
        
        // Benchmark raw parsing
        long rawTime = benchmarkMethod(() -> {
            try {
                return parser.parseFromFileRaw(filePath);
            } catch (BDEngineParsingException e) {
                throw new RuntimeException(e);
            }
        }, "Raw Parsing");
        
        // Benchmark parsing with transforms
        long fullTime = benchmarkMethod(() -> {
            try {
                return parser.parseFromFile(filePath);
            } catch (BDEngineParsingException e) {
                throw new RuntimeException(e);
            }
        }, "Full Parsing (with transforms)");
        
        // Benchmark transform calculation only
        try {
            List<ProjectElement> elements = parser.parseFromFileRaw(filePath);
            long transformTime = benchmarkMethod(() -> {
                parser.calculateWorldTransformsForElements(elements);
                return elements;
            }, "Transform Calculation Only");
            
            System.out.println("Transform overhead: " + (transformTime) + " ms");
        } catch (BDEngineParsingException e) {
            System.err.println("Benchmark failed: " + e.getMessage());
        }
        
        System.out.println("Full parsing overhead: " + (fullTime - rawTime) + " ms");
    }
    
    private long benchmarkMethod(Supplier<List<ProjectElement>> method, String name) {
        System.gc(); // Suggest garbage collection before benchmark
        
        long startTime = System.currentTimeMillis();
        List<ProjectElement> result = method.get();
        long endTime = System.currentTimeMillis();
        
        long duration = endTime - startTime;
        
        System.out.println(name + ":");
        System.out.println("  Time: " + duration + " ms");
        System.out.println("  Elements: " + parser.getTotalElementCount(result));
        System.out.println();
        
        return duration;
    }
}
```
