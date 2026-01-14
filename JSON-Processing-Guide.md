# mORMot 2 JSON Processing - Complete Guide

**A comprehensive reference for IDocList, IDocDict, and IDocDicts interfaces**

## Table of Contents

### Core Documentation

1. **[Overview](JSON-01-Overview)**
   - What are IDocList/IDocDict?
   - Design Philosophy (Python-like API)
   - Relationship with TDocVariant
   - Use Cases & Quick Examples

2. **[Type System](JSON-02-Type-System)**
   - Interface Hierarchy (ISerializable → IDocAny → IDocList/IDocDict)
   - Array Types (IDocDicts)
   - TDocVariantModel Options
   - Type Relationship Diagrams

3. **[Creating Instances](JSON-03-Creating-Instances)**
   - Creating IDocList (DocList, DocListFromResults)
   - Creating IDocDict (DocDict, DocDictFromKeys)
   - Creating IDocDicts (DocDictDynArray)
   - Weak References vs Deep Copies
   - Complete Factory Function Reference

4. **[IDocList Guide](JSON-04-IDocList-Guide)**
   - Accessing Elements (typed accessors)
   - Modifying Operations (Append, Insert, Delete)
   - Iteration (for-in, Range, Objects)
   - Searching & Filtering (Filter, Find, Reduce)
   - Sorting (Sort, SortByKeyValue)
   - Complete Method Reference

5. **[IDocDict Guide](JSON-05-IDocDict-Guide)**
   - Accessing Values (typed accessors, Get methods)
   - Modifying Operations (Update, Merge, SetDefault)
   - Path-Based Access (PathDelim)
   - Iteration (Keys, Values, Pairs)
   - Complete Method Reference

6. **[IDocDicts Guide](JSON-06-IDocDicts-Guide)**
   - Type Definition & Use Cases
   - Creating Methods (DocDictDynArray vs ObjectsDicts)
   - Iteration Patterns
   - Conversion Operations (IDocDicts ↔ IDocList)
   - Memory Management Considerations
   - Common Application Patterns

7. **[ORM Integration](JSON-07-ORM-Integration)**
   - ORM Query Result Formats (Expanded vs Non-Expanded)
   - jsonfromresults Parameter Explained
   - DocListFromResults vs DocDictDynArray
   - Performance Comparison (2-3x improvement)
   - InitArrayFromResults Internals
   - ORM Best Practices

### Advanced Topics

8. **[JSON Serialization](JSON-08-Serialization)**
   - IDocList/IDocDict to JSON
   - IDocDicts Serialization
   - Format Options (jsonCompact, jsonHumanReadable)
   - Record Type JSON Serialization (RTTI Registration)

9. **[Error Handling](JSON-09-Error-Handling)**
   - Parse Failure Behaviors
   - Error Detection Methods
   - Complete Behavior Comparison Table
   - Exception Scenarios

10. **[Memory Management](JSON-10-Memory-Management)**
    - Interface Reference Counting
    - Weak References vs Deep Copies
    - Objects Iterator Weak References
    - IDocDicts Reference Behavior
    - When to Use Copy
    - Avoiding Memory Leaks

### Reference & Examples

11. **[Complete API Reference](JSON-11-API-Reference)**
    - IDocAny Interface
    - IDocList Interface (properties & methods)
    - IDocDict Interface (properties & methods)
    - Factory Functions Index
    - Enumerator Types
    - TDocVariantModel Constants

12. **[Practical Examples](JSON-12-Examples)**
    - Basic Operations (parse, build, transform)
    - ORM Integration Examples (queries, batch processing, reports)
    - Advanced Applications (export, merge, nested structures)
    - Error Handling Examples

13. **[FAQ](JSON-13-FAQ)**
    - IDocList vs TDocVariant - Which to Choose?
    - When to Use IDocDicts?
    - Why Prefer DocListFromResults?
    - How to Handle Large Datasets?
    - Memory Leak Troubleshooting
    - Performance Optimization Pitfalls

### Appendix

14. **[Appendix](JSON-14-Appendix)**
    - Complete Type Definitions
    - Method Signature Quick Reference
    - Performance Testing Methodology
    - Related Resources & Links
    - Update History

---

## Quick Navigation

### By Task

- **Parse JSON** → [Creating Instances](JSON-03-Creating-Instances)
- **Filter Data** → [IDocList Guide - Filtering](JSON-04-IDocList-Guide.md#searching--filtering)
- **ORM Results** → [ORM Integration](JSON-07-ORM-Integration)
- **Export JSON** → [JSON Serialization](JSON-08-Serialization)
- **Memory Leaks** → [Memory Management](JSON-10-Memory-Management)

### By Experience Level

- **Beginner** → Start with [Overview](JSON-01-Overview) → [Creating Instances](JSON-03-Creating-Instances)
- **Intermediate** → [IDocList Guide](JSON-04-IDocList-Guide) + [IDocDict Guide](JSON-05-IDocDict-Guide)
- **Advanced** → [ORM Integration](JSON-07-ORM-Integration) + [Memory Management](JSON-10-Memory-Management)

---

## Document Information

- **Version**: 1.0
- **Last Updated**: 2025-12-24
- **Applies to**: mORMot 2.4+ (version 2.4.13376)
- **Related Units**: `mormot.core.variants`, `mormot.core.json`, `mormot.orm.core`
- **Source Location**: `src/core/mormot.core.variants.pas`

## Contributing

This documentation is part of the Claude_Mormot.wiki project. For updates or corrections, please refer to the repository guidelines.

---

**Next**: Start with [Chapter 1: Overview](JSON-01-Overview) →
