# Components for creating Java types using Lyrics

## TypeModel

The entry point describing the entire schema needed to create a java type.

### Attributes


***


**1. type [`Type`]**

**Applicable for:** CLASS, ENUM, ENUM_WITH_FIELDS, ANNOTATION, INTERFACE

An enum value that indicates what java type is to be constructed. Possible values are CLASS, ENUM, ANNOTATION and INTERFACE.

**JSON Example:**

    { 
        "type": "CLASS"
    }


***


**2. modifiers [`Modifier[]`]**

**Applicable for:** CLASS, ENUM, ENUM_WITH_FIELDS, ANNOTATION, INTERFACE

An array of enums describing the modifiers to be added to the under construction type. Leave empty if no modifiers are to be used.

**JSON Example:**

    { 
        "modifiers": [
           "PUBLIC"
        ]
    }


***


**3. genericVariables [`List<GenericVariableModel>`]**

**Applicable for:** CLASS, INTERFACE

A list of GenericVariableModels which declares all the generic variables and their bounds that are to be used with the under construction type.

**JSON Example: (Simple)**

    { 
        "genericVariables": [
           {
               "name": "T",
               "bounds": "com.lyrics.GenericExtension"
           }
        ]
    }

**Generated Code**

    class Test<T extends GenericExtension> {
        
    }

**JSON Example: (Complex)**

    { 
        "genericVariables": [
           "T",
           {
               "name": "S",
               "bounds": [
                   "com.lyrics.Bound",
                   {
                       "type": "com.lyrics.GenericExtension",
                       "types": [
                           "T"
                       ]
                   }
               ]
           }
        ]
    }

**Generated Code**

    class Test<T, S extends Bound & GenericExtension<T>> {
        
    }


***


**4. extendsType [`VariableModel`]**

**Applicable for:** CLASS

A VariableModel describing the java class that is extended by the under construction class.

**JSON Example: (Simple)**

    { 
        "extendsType": "com.lyrics.SuperClass"
    }

**Generated Code**

    class Test extends SuperClass {
        
    }

**JSON Example: (Complex)**

    { 
        "extendsType": {
           "type": "com.lyrics.SuperClass",
           "types": [
              "java.lang.String"
           ]
        }
    }

**Generated Code**

    class Test extends SuperClass<String> {
        
    }


***


**5. interfaces [`Set<VariableModel>`]**

**Applicable for:** CLASS, INTERFACE

A Set of VariableModels describing the interfaces that are implemented by the under construction class or interface.

**JSON Example: (Simple)**

    { 
        "interfaces": "com.lyrics.Interface"
    }

**Generated Code**

    class Test implements Interface {
        
    }

**JSON Example: (Complex)**

    { 
        "interfaces": [
           {
               "type": "com.lyrics.Interface",
               "types": [
                   "T"
               ]
           },
           "com.lyrics.Interface2"
        ]
    }

**Generated Code**

    class Test implements Interface<T>, Interface2 {
        
    }


***


**6. annotations [`List<AnnotationModel>`]**

**Applicable for:** CLASS, ENUM, ENUM_WITH_FIELDS, ANNOTATION, INTERFACE

A List of AnnotationModels describing the annotations that are to put on the under construction type.

**JSON Example: (Simple)**

    { 
        "annotations": "com.lyrics.Annotation"
    }

**Generated Code**

    @Annotation
    class Test {
        
    }

**JSON Example: (Complex)**

    { 
        "annotations": [
           {
               "className": "com.lyrics.Annotation",
               "members": {
                   "value": "Test",
                   "name": "Test2"
               }
           },
           "com.lyrics.Annotation1"
        ]
    }

**Generated Code**

    @Annotation(value = "Test", name = "Test2")
    @Annoatation1
    class Test {
        
    }


***


**7. fields [`Map<String, FieldModel>`]**

**Applicable for:** CLASS, ENUM_WITH_FIELDS

A Map of field name to FieldModel describing the fields that are to be declared in the under construction class or enum.

**JSON Example: (Simple)**

    { 
        "fields": {
            "one": { 
                "fieldType": "LONG"
            },
            "two": {
                "fieldType": "OBJECT",
                "type": "com.lyrics.Class1"
            }
        }
    }

**Generated Code**

    class Test {
        Long one;
        Class1 two;
    }

**JSON Example: (Complex)**

    { 
        "fields": {
            "one": { 
                "fieldType": "LONG",
                "primitive": true,
                "array": true
            },
            "two": {
                "fieldType": "OBJECT",
                "type": {
                    "type": "com.lyrics.Class1",
                    "types": [
                        "T",
                        {
                            "type": "java.util.List",
                            "types": [
                                "S"
                            ]
                        }
                    ]
                }
            }
        }
    }

**Generated Code**

    class Test {
        long[] one;
        Class1<T, List<S>> two;
    }


***


**8. methods [`Map<String, MethodModel>`]**

**Applicable for:** ANNOTATION, INTERFACE

A Map of method name to MethodModel describing the methods that are to be declared in the under construction annotation or interface.

**JSON Example: (Simple)**

    { 
        "methods": {
            "one": { 
                "returnType": {
                    "fieldType": "STRING"
                },
                "defaultValue": "def"
            },
            "two": {
                "returnType": {
                    "fieldType": "OBJECT",
                    "type": "com.lyrics.Class1"
                }
            }
        }
    }

**Generated Code**

    @interface Test {
        String one() default "def";
        Class1 two();
    }

**JSON Example: (Complex)**

    { 
        "methods": {
            "one": { 
                "returnType": {
                    "fieldType": "STRING"
                },
                "parameters": [
                    {
                        "name": "abc",
                        "fieldType": "SHORT",
                        "primitive": true
                    }
                ]
            },
            "two": {
                "returnType": null,
                "parameters": [
                    {
                        "name": "abc",
                        "fieldType": "SHORT",
                        "primitive": true
                    },
                    {
                        "name": "xyz",
                        "fieldType": "OBJECT",
                        "type": {
                            "type": "java.util.Map",
                            "types": [
                                "java.lang.String",
                                "S"
                            ]
                        }
                    }
                ]
            }
        }
    }

**Generated Code**

    interface Test {
        String one(short abc);
        void two(short abc, Map<String, S> xyz);
    }


***


**9. values [`List<String>`]**

**Applicable for:** ENUM

A list of enum values to be used in the under construction enum.

**JSON Example:**

    { 
        "values": [
            "one",
            "two"
        ]
    }

**Generated Code**

    enum Test {
        one,
        two;
    }


***


**10. valuesWithFields [`Map<String, Object[]>`]**

**Applicable for:** ENUM_WITH_FIELDS

A Map of enum value to an array of objects to be passed as constructor variables to the under construction enum.

**JSON Example:**

    { 
        "values": {
            "one": [ 1, "abc" ],
            "two": [ 2, "xyz" ]
        }
    }

**Generated Code**

    enum Test {
        one(1, "abc"),
        two(2, "xyz");
    }


***


**11. fieldOrder [`List<String>`]**

**Applicable for:** ENUM_WITH_FIELDS, CLASS

A list of Strings that define the order in which the declared fields are supposed to occur in the constructor of the under construction enum.

**JSON Example:**

    { 
        "values": {
            "one": [ 1, "abc" ],
            "two": [ 2, "xyz" ]
        },
        "fields": {
            "num": {
                "fieldType": "INTEGER"
            },
            "text": {
                "fieldType": "STRING"
            }
        },
        "fieldOrder": [
            "num",
            "text"
        ]
    }

**Generated Code**

    enum Test {
        one(1, "abc"),
        two(2, "xyz");

        Integer num;
        String text;

        Test(Integer num, String text) {
            this.num = num;
            this.text = text;
        }
    }


When used while generating a CLASS, the list indicates the order in which the properties of the class are supposed to be serialized in when serialized with a library such as Jackson, Gson etc.

***


**12. inclusion [`InclusionType`]**

**Applicable for:** CLASS

An enum value that indicates the serialization configuration for what should be included when an object of the under-construction class is serialized. Possible values are: ALWAYS, NON_NULL, NON_DEFAULT, NON_EMPTY, DEFAULT_INCLUSION. Invokes the `globalInclusionRule` from `RuleSet` which reacts based on the AnnotationStyle/s configured in the `Tune`.


***


**13. subTypes [`SubTypeModel`]**

**Applicable for:** CLASS

A SubTypeModel value that indicates the subtypes of the under construction class to be considered while deserializing an object this class or any subtype. Invokes the `subtypeRule` from `RuleSet` which reacts based on the AnnotationStyle/s configured in the `Tune`.


***


**14. retention [`RetentionPolicy`]**

**Applicable for:** ANNOTATION

An enum value that indicates till when is the usage of the under construction annotation to kept by the compiler.

**JSON Example:**

    { 
        "retention": "RUNTIME"
    }


***


**15. elementTypes [`ElementType[]`]**

**Applicable for:** ANNOTATION

An array of ElementType values that indicate the type of constructs that the under construction annotation is allowed to be placed on.

**JSON Example:**

    { 
        "elementTypes": [
            "METHOD",
            "FIELD"
        ]
    }


***


**16. testSuperEquality [`boolean`]**

**Applicable for:** CLASS, ENUM_WITH_FIELDS

A boolean value that indicates whether equals and hashcode methods of the super class should be invoked while constructing the equals and hashcode methods of the under construction class. By default, it is not invoked.

**JSON Example:**

    { 
        "testSuperEquality": true
    }


***