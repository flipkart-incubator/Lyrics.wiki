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

**2. modifiers [Modifier[]]**

**Applicable for:** CLASS, ENUM, ANNOTATION, INTERFACE

An array of enums describing the modifiers to be added to the under construction type. Leave empty if no modifiers are to be used.

**JSON Example:**

    { 
        "modifiers": [
           "PUBLIC"
        ]
    }

**3. genericVariables [List<GenericVariableModel>]**

**Applicable for:** CLASS, INTERFACE

A list of GenericVariableModels which declares all the generic variables and the classes extended by them that are to be used with the under construction type.

**JSON Example:**

    { 
        "genericVariables": [
           {
               "name": "T",
               "extendsType": "com.lyrics.GenericExtension"
           }
        ]
    }

**4. extendsType [VariableModel]**

**Applicable for:** CLASS

A VariableModel describing the java class that is extended by the under construction class.

**JSON Example:**

    { 
        "extendsType": {
           "type": "com.lyrics.SuperClass",
           "types": [
              "T"
           ]
        }
    }