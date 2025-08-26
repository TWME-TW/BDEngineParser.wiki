# Changelog

All notable changes to BDEngineParser will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.2.1] - 2024-08-27

### Added

- Comprehensive documentation and wiki
- Enhanced README with detailed examples
- Support for .bdengine file format parsing
- Base64-encoded, gzip-compressed file parsing methods
- Advanced transform manipulation utilities
- Performance optimization guidelines

### Enhanced

- Improved error handling with more specific exception messages
- Better input validation for all parsing methods
- Enhanced Javadoc documentation
- Extended API reference documentation

### Fixed

- Minor performance improvements in transform calculations
- Better memory usage for large project files
- Improved error messages for debugging

## [2.2.0] - Previous Release

### Added

- World transform calculation for all elements
- Support for custom Gson instances
- Raw parsing methods for performance optimization
- Element counting utilities
- Custom axis-angle rotation matrix creation

### Features

- Parse from files, input streams, and JSON strings
- Automatic world transform calculation
- Support for hierarchical element structures
- Comprehensive error handling with BDEngineParsingException
- Support for various element types (collections, displays, etc.)

### Dependencies

- Gson 2.13.1 or higher
- JOML 1.10.8 or higher
- Java 17 or higher

## Previous Versions

### [2.1.x] - Legacy Support

- Basic JSON parsing functionality
- Core model classes
- Initial transform support

### [2.0.x] - Major Release

- Complete rewrite for better performance
- Enhanced model structure
- Improved API design

### [1.x] - Initial Releases

- Basic BDEngine project parsing
- Simple JSON support
- Core functionality implementation

## Planned Features

### [Future Releases]

- Enhanced performance optimizations
- Additional file format support
- Streaming parsing for extremely large files
- Plugin system for custom element processors
- Integration with popular 3D libraries
- Advanced filtering and search capabilities
- Export functionality to various formats

## Migration Guide

### From 2.1.x to 2.2.x

No breaking changes. All existing code should work without modifications.

### From 2.0.x to 2.2.x

- Update dependency version in your build configuration
- Consider using new .bdengine parsing methods for compressed files
- Utilize enhanced error handling capabilities
- Take advantage of performance improvements with raw parsing

### From 1.x to 2.2.x

Major API changes. Please refer to the updated documentation and examples for migration guidance.

## Support and Compatibility

### Java Version Support

- **2.2.x**: Java 17+
- **2.1.x**: Java 11+
- **2.0.x**: Java 8+
- **1.x**: Java 8+

### Dependency Compatibility

- **Gson**: 2.13.1+ (recommended), 2.8.9+ (minimum)
- **JOML**: 1.10.8+ (recommended), 1.10.0+ (minimum)

## Contributing

We welcome contributions! Please see our contributing guidelines and feel free to:

- Report bugs and issues
- Suggest new features
- Submit pull requests
- Improve documentation
- Share usage examples

Visit our [GitHub repository](https://github.com/TWME-TW/BDEngineParser) to get involved.

## License

This project is licensed under the terms specified in the [LICENSE](https://github.com/TWME-TW/BDEngineParser/blob/master/LICENSE) file.
