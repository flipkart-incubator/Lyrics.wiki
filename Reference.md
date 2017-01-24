# Components for creating POJOs using Lyrics

## TypeModel

The entry point describing the entire schema needed to create a java type.

### Attributes


**1. type [Type]**

**Applicable for:** CLASS, ENUM, ANNOTATION, INTERFACE

An enum value that indicates what java type is to be constructed. Possible values are CLASS, ENUM, ANNOTATION and INTERFACE.

**JSON Example:**

    { 
        "type": "CLASS"
    }