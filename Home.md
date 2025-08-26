# BDEngineParser Wiki

Welcome to the official Wiki for BDEngineParser! This comprehensive documentation provides everything you need to know about the BDEngine Parser Library.

## Table of Contents

- [Quick Start](Quick-Start)
- [API Reference](API-Reference)
- [Model Classes](Model-Classes)
- [Error Handling](Error-Handling)
- [Advanced Features](Advanced-Features)
- [Examples](Examples)
- [FAQ](FAQ)
- [Changelog](Changelog)

## What is BDEngineParser?

BDEngineParser is a powerful Java library designed for parsing BDEngine project structures. It supports two main file formats:

1. **Traditional JSON Format** - Standard JSON files containing element definitions, transformations, and hierarchical structure
2. **Native .bdengine Format** - Base64-encoded, gzip-compressed optimized format

## Key Features

- ✅ **Multiple Input Format Support** - JSON and .bdengine files
- ✅ **Automatic World Transform Calculation** - Calculates world coordinate transformations for all project elements
- ✅ **Flexible API** - Supports file paths, input streams, and direct string parsing
- ✅ **Raw Parsing Options** - Optional fast parsing without transform calculations
- ✅ **Custom Gson Instance Support** - Allows custom JSON serialization settings
- ✅ **Comprehensive Error Handling** - Detailed exception information and error handling
- ✅ **Performance Optimized** - Optimized for large project hierarchies

## System Requirements

- Java 17 or higher
- Gson 2.13.1 or higher
- JOML 1.10.8 or higher

## Quick Example

```java
import dev.twme.bdengineparser.BDEngineParser;
import dev.twme.bdengineparser.model.ProjectElement;

BDEngineParser parser = new BDEngineParser();

// Parse JSON file
List<ProjectElement> elements = parser.parseFromFile("project.json");

// Parse .bdengine file
List<ProjectElement> bdElements = parser.parseBDEngineFile("project.bdengine");

// Get total element count in the project
int totalCount = parser.getTotalElementCount(elements);
```

## Getting Started

If you're new to BDEngineParser, we recommend starting with the [Quick Start](Quick-Start) guide.

## Need Help?

- Check the [API Reference](API-Reference) for complete API documentation
- Browse [Examples](Examples) for real-world usage scenarios
- Read the [FAQ](FAQ) for common questions and solutions
- Visit [GitHub Issues](https://github.com/TWME-TW/BDEngineParser/issues) to report issues or seek help
