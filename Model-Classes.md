# Model Classes

This document describes the model classes used by BDEngineParser to represent BDEngine project elements.

## ProjectElement

The main class representing an element in a BDEngine project.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `name` | `String` | The name of the element (e.g., "oak_fence[east=true,south=true]") |
| `isCollection` | `Boolean` | Whether this element is a collection |
| `isBackCollection` | `Boolean` | Whether this element is a back collection |
| `isItemDisplay` | `Boolean` | Whether this element is displayed as an item |
| `isBlockDisplay` | `Boolean` | Whether this element is displayed as a block |
| `isTextDisplay` | `Boolean` | Whether this element is displayed as text |
| `nbt` | `String` | Additional NBT data associated with this element |
| `transforms` | `List<Double>` | List of transformation values |
| `children` | `List<ProjectElement>` | Child elements |
| `defaultTransform` | `DefaultTransform` | Default transformation settings |
| `tagHead` | `TagHead` | Tag head information |
| `textureValueList` | `List<String>` | List of texture values |
| `paintTexture` | `Object` | Paint texture data |
| `defaultTextureValue` | `String` | Default texture value |
| `options` | `TextOptions` | Text display options |
| `brightness` | `Brightness` | Brightness settings |
| `worldTransform` | `Matrix4f` | Calculated world transformation matrix (transient) |

### Methods

#### Basic Properties

```java
// Name
String getName()
void setName(String name)

// Collection status
Boolean getIsCollection()
void setIsCollection(Boolean collection)

Boolean getIsBackCollection()
void setIsBackCollection(Boolean backCollection)

// Display types
Boolean getIsItemDisplay()
void setIsItemDisplay(Boolean itemDisplay)

Boolean getIsBlockDisplay()
void setIsBlockDisplay(Boolean blockDisplay)

Boolean getIsTextDisplay()
void setIsTextDisplay(Boolean textDisplay)
```

#### Data Properties

```java
// NBT data
String getNbt()
void setNbt(String nbt)

// Transformations
List<Double> getTransforms()
void setTransforms(List<Double> transforms)

// Texture information
List<String> getTextureValueList()
void setTextureValueList(List<String> textureValueList)

Object getPaintTexture()
void setPaintTexture(Object paintTexture)

String getDefaultTextureValue()
void setDefaultTextureValue(String defaultTextureValue)
```

#### Hierarchical Structure

```java
// Children
List<ProjectElement> getChildren()
void setChildren(List<ProjectElement> children)
```

#### Transform and Settings

```java
// World transform (calculated by parser)
Matrix4f getWorldTransform()
void setWorldTransform(Matrix4f worldTransform)

// Default transformations
DefaultTransform getDefaultTransform()
void setDefaultTransform(DefaultTransform defaultTransform)

// Tag head
TagHead getTagHead()
void setTagHead(TagHead tagHead)

// Text options
TextOptions getOptions()
void setOptions(TextOptions options)

// Brightness
Brightness getBrightness()
void setBrightness(Brightness brightness)
```

### Usage Examples

```java
// Access basic information
ProjectElement element = elements.get(0);
System.out.println("Element name: " + element.getName());
System.out.println("Is collection: " + element.getIsCollection());

// Check display types
if (Boolean.TRUE.equals(element.getIsItemDisplay())) {
    System.out.println("This is an item display");
}

// Access children
if (element.getChildren() != null) {
    System.out.println("Has " + element.getChildren().size() + " children");
    for (ProjectElement child : element.getChildren()) {
        System.out.println("Child: " + child.getName());
    }
}

// Access world transform
Matrix4f transform = element.getWorldTransform();
if (transform != null) {
    System.out.println("World transform is available");
    // Use transform for rendering or calculations
}
```

---

## DefaultTransform

Represents default transformation settings for an element.

### Properties

The specific properties depend on the BDEngine specification. Common properties may include:
- Position offsets
- Rotation values  
- Scale factors
- Transformation order

---

## TagHead

Contains tag head information for elements.

### Properties

The exact structure depends on the BDEngine specification and may include:
- Tag identifiers
- Display properties
- Metadata information

---

## TextOptions

Represents text display options for text elements.

### Properties

Common text options may include:
- Font settings
- Color information
- Alignment properties
- Size specifications

---

## Brightness

Represents brightness settings for elements.

### Properties

Brightness settings typically include:
- Light levels
- Ambient lighting
- Shadow properties

---

## Rotation

Represents rotation transformation data.

### Properties

Rotation information may include:
- Rotation angles
- Rotation axes
- Rotation order

---

## Working with Nested Elements

BDEngine projects often contain deeply nested element hierarchies. Here's how to traverse them:

### Recursive Traversal

```java
public void processElementRecursively(ProjectElement element) {
    // Process current element
    System.out.println("Processing: " + element.getName());
    
    // Process children recursively
    if (element.getChildren() != null) {
        for (ProjectElement child : element.getChildren()) {
            processElementRecursively(child);
        }
    }
}

// Usage
for (ProjectElement rootElement : elements) {
    processElementRecursively(rootElement);
}
```

### Breadth-First Traversal

```java
import java.util.Queue;
import java.util.LinkedList;

public void processElementsBreadthFirst(List<ProjectElement> rootElements) {
    Queue<ProjectElement> queue = new LinkedList<>();
    queue.addAll(rootElements);
    
    while (!queue.isEmpty()) {
        ProjectElement element = queue.poll();
        
        // Process current element
        System.out.println("Processing: " + element.getName());
        
        // Add children to queue
        if (element.getChildren() != null) {
            queue.addAll(element.getChildren());
        }
    }
}
```

### Finding Specific Elements

```java
public ProjectElement findElementByName(List<ProjectElement> elements, String name) {
    for (ProjectElement element : elements) {
        if (name.equals(element.getName())) {
            return element;
        }
        
        // Search in children
        if (element.getChildren() != null) {
            ProjectElement found = findElementByName(element.getChildren(), name);
            if (found != null) {
                return found;
            }
        }
    }
    return null;
}
```

### Filtering Elements by Type

```java
import java.util.stream.Collectors;

// Find all item displays
List<ProjectElement> itemDisplays = elements.stream()
    .filter(e -> Boolean.TRUE.equals(e.getIsItemDisplay()))
    .collect(Collectors.toList());

// Find all collections  
List<ProjectElement> collections = elements.stream()
    .filter(e -> Boolean.TRUE.equals(e.getIsCollection()))
    .collect(Collectors.toList());

// Find elements with children
List<ProjectElement> parents = elements.stream()
    .filter(e -> e.getChildren() != null && !e.getChildren().isEmpty())
    .collect(Collectors.toList());
```
