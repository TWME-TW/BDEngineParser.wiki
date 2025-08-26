# API Reference

Complete reference documentation for the BDEngineParser API.

## BDEngineParser Class

The main class for parsing BDEngine project files.

### Constructors

#### `BDEngineParser()`
Creates a BDEngineParser with default Gson instance.

```java
BDEngineParser parser = new BDEngineParser();
```

#### `BDEngineParser(Gson gson)`
Creates a BDEngineParser with a custom Gson instance.

```java
Gson customGson = new GsonBuilder().setPrettyPrinting().create();
BDEngineParser parser = new BDEngineParser(customGson);
```

---

## JSON Parsing Methods

### With Transform Calculation

#### `parseFromFile(String filePath)`
Parses a JSON BDEngine project file and calculates world transforms.

**Parameters:**
- `filePath` - Path to the JSON file

**Returns:** `List<ProjectElement>` - List of parsed elements with world transforms

**Throws:** `BDEngineParsingException`, `IllegalArgumentException`

```java
List<ProjectElement> elements = parser.parseFromFile("project.json");
```

#### `parseFromInputStream(InputStream inputStream)`
Parses JSON data from an InputStream and calculates world transforms.

**Parameters:**
- `inputStream` - InputStream containing JSON data

**Returns:** `List<ProjectElement>` - List of parsed elements with world transforms

**Throws:** `BDEngineParsingException`, `IllegalArgumentException`

```java
try (FileInputStream fis = new FileInputStream("project.json")) {
    List<ProjectElement> elements = parser.parseFromInputStream(fis);
}
```

#### `parseJsonString(String jsonString)`
Parses a JSON string and calculates world transforms.

**Parameters:**
- `jsonString` - JSON string to parse

**Returns:** `List<ProjectElement>` - List of parsed elements with world transforms

**Throws:** `BDEngineParsingException`, `IllegalArgumentException`

```java
String json = "[{\"name\":\"element1\"}]";
List<ProjectElement> elements = parser.parseJsonString(json);
```

### Without Transform Calculation (Raw)

#### `parseFromFileRaw(String filePath)`
Parses a JSON BDEngine project file without calculating world transforms.

**Parameters:**
- `filePath` - Path to the JSON file

**Returns:** `List<ProjectElement>` - List of parsed elements without world transforms

**Throws:** `BDEngineParsingException`, `IllegalArgumentException`

#### `parseFromInputStreamRaw(InputStream inputStream)`
Parses JSON data from an InputStream without calculating world transforms.

**Parameters:**
- `inputStream` - InputStream containing JSON data

**Returns:** `List<ProjectElement>` - List of parsed elements without world transforms

**Throws:** `BDEngineParsingException`, `IllegalArgumentException`

#### `parseJsonStringRaw(String jsonString)`
Parses a JSON string without calculating world transforms.

**Parameters:**
- `jsonString` - JSON string to parse

**Returns:** `List<ProjectElement>` - List of parsed elements without world transforms

**Throws:** `BDEngineParsingException`, `IllegalArgumentException`

---

## .bdengine Parsing Methods

### With Transform Calculation

#### `parseBDEngineFile(String filePath)`
Parses a .bdengine file (base64-encoded, gzip-compressed) and calculates world transforms.

**Parameters:**
- `filePath` - Path to the .bdengine file

**Returns:** `List<ProjectElement>` - List of parsed elements with world transforms

**Throws:** `BDEngineParsingException`, `IllegalArgumentException`

```java
List<ProjectElement> elements = parser.parseBDEngineFile("project.bdengine");
```

#### `parseBDEngineInputStream(InputStream inputStream)`
Parses .bdengine data from an InputStream and calculates world transforms.

**Parameters:**
- `inputStream` - InputStream containing .bdengine data

**Returns:** `List<ProjectElement>` - List of parsed elements with world transforms

**Throws:** `BDEngineParsingException`, `IllegalArgumentException`

#### `parseBDEngineString(String base64String)`
Parses a base64-encoded, gzip-compressed string and calculates world transforms.

**Parameters:**
- `base64String` - Base64-encoded string containing gzip-compressed JSON data

**Returns:** `List<ProjectElement>` - List of parsed elements with world transforms

**Throws:** `BDEngineParsingException`, `IllegalArgumentException`

```java
String base64Data = "H4sIAAAAAAAAA...";
List<ProjectElement> elements = parser.parseBDEngineString(base64Data);
```

### Without Transform Calculation (Raw)

#### `parseBDEngineFileRaw(String filePath)`
Parses a .bdengine file without calculating world transforms.

#### `parseBDEngineInputStreamRaw(InputStream inputStream)`
Parses .bdengine data from an InputStream without calculating world transforms.

#### `parseBDEngineStringRaw(String base64String)`
Parses a base64-encoded, gzip-compressed string without calculating world transforms.

---

## Transform Calculation Methods

#### `calculateWorldTransformsForElements(List<ProjectElement> rootElements)`
Calculates world transforms for a pre-parsed list of ProjectElements.

**Parameters:**
- `rootElements` - List of root ProjectElements

**Returns:** `void` - Modifies elements in-place

```java
List<ProjectElement> elements = parser.parseFromFileRaw("project.json");
parser.calculateWorldTransformsForElements(elements);
```

#### `createAxisAngleRotationMatrix(float axisX, float axisY, float axisZ, float angleRad)`
Creates a 4x4 matrix representing a rotation around an arbitrary axis.

**Parameters:**
- `axisX` - X-component of rotation axis
- `axisY` - Y-component of rotation axis
- `axisZ` - Z-component of rotation axis
- `angleRad` - Angle in radians

**Returns:** `Matrix4f` - Rotation matrix

**Throws:** `IllegalArgumentException` if axis has zero length

```java
Matrix4f rotation = parser.createAxisAngleRotationMatrix(1.0f, 0.0f, 0.0f, Math.PI/4);
```

#### `createAxisAngleRotationMatrix(Vector3f axis, float angleRad)`
Creates a 4x4 matrix representing a rotation around an arbitrary axis.

**Parameters:**
- `axis` - Vector3f representing rotation axis
- `angleRad` - Angle in radians

**Returns:** `Matrix4f` - Rotation matrix

**Throws:** `IllegalArgumentException` if axis is null or zero vector

```java
Vector3f yAxis = new Vector3f(0, 1, 0);
Matrix4f rotation = parser.createAxisAngleRotationMatrix(yAxis, Math.PI/2);
```

---

## Utility Methods

#### `getTotalElementCount(List<ProjectElement> rootElements)`
Calculates the total number of elements (including all children recursively).

**Parameters:**
- `rootElements` - List of root ProjectElement objects

**Returns:** `int` - Total count of all elements (returns 0 if list is null or empty)

```java
int totalElements = parser.getTotalElementCount(elements);
System.out.println("Project contains " + totalElements + " elements");
```

---

## Exception Handling

### BDEngineParsingException

The main exception thrown by parsing methods. Common error scenarios:

- **Invalid file paths** - File does not exist or is not accessible
- **File read errors** - IO errors while reading files
- **JSON syntax errors** - Malformed JSON content
- **Null/empty inputs** - Null or empty parameters
- **Base64 decoding errors** - Invalid base64 encoding in .bdengine files
- **Gzip decompression errors** - Corrupted compression in .bdengine files

```java
try {
    List<ProjectElement> elements = parser.parseFromFile("project.json");
} catch (BDEngineParsingException e) {
    System.err.println("Parsing failed: " + e.getMessage());
    e.printStackTrace();
}
```

### IllegalArgumentException

Thrown for invalid method parameters:

- Null file paths, input streams, or strings
- Empty file paths
- Zero-length rotation axis vectors

```java
try {
    parser.parseFromFile(null); // Throws IllegalArgumentException
} catch (IllegalArgumentException e) {
    System.err.println("Invalid parameter: " + e.getMessage());
}
```
