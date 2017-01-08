_This wiki contains three kind of information: How to use the project, how to work with the source code of the project and general information about the architecture and the internal processes._

## Basic Use
The project can be used in two different ways. One can use the project as an Eclipse Plugin through the `MainHandler` class, or address directly the main class `EcoreMetamodelExtraction`.

1. When using it as a plugin, a simple dialog allows choosing a Java project which is then used to extract a metamodel. The metamodel is saved with the saving strategy specified in the properties file. To use the project this way, run the project as Eclipse Application.

2. When working with the class `EcoreMetamodelExtraction` directly, it offers three simple methods to work with. The method `getProperties()` grants access to the instance of the class ExtractionProperties, which allows to configure the extraction process programmatically (see [Properties](https://github.com/tsaglam/EcoreMetamodelExtraction/wiki/5.-Properties)). This can also be done through editing the properties file before running the program. With the methods `extractFrom()` and `extractAndSaveFrom()` the metamodel extraction is started for a given `IProject`.

## Extraction Table
The extraction of different elements of the language Java is depicted in the extraction table. The left column contains the Java elements that get extracted. The middle column contains the elements which are used to represent the extracted elements in the internal intermediate model. The right column contains the Ecore elements which are generated from the intermediate model.

| Java model (implicit)     | Intermediate Model      | Ecore Metametamodel        |
| ------------------------- | ----------------------- | -------------------------- |
| Package                   | ExtractedPackage        | EPackage                   |
| Type                      | ExtractedType           | EClassifier                |
| Class                     | ExtractedClass          | EClass                     |
| Interface                 | ExtractedInterface      | EClass                     |
| Enum                      | ExtractedEnumeration    | EEnum                      |
| Enumeral                  | String                  | EEnumLiteral               |
| Attribute                 | ExtractedAttribute      | EAttribute                 |
| Method                    | ExtractedMethod         | EOperation                 |
| Method Parameter          | ExtractedParameter      | EParameter                 |
| Method Return Type        | ExtractedDataType       | EClassifier / EGenericType |
| Method Throws Declaration | ExtractedDataType       | EClassifier / EGenericType |
| Generic Type Parameter    | ExtractedTypeParameter  | ETypeParameter             |
| Generic Type Argument     | ExtractedDataType       | EGenericType               |
| Generic Type Bound        | ExtractedDataType       | EGenericType               |

## General Architecture
Even though the project consists out of eight packages, the general architecture can be broken down to three parts: The project parser, the intermediate model and the metamodel generator. The parser analyzes a Java project using the JDT API and extracts all the information the implicit model of the Java code contains. With these information the parser then builds an intermediate model. The generator then uses the intermediate model to build an Ecore metamodel. The Ecore metamodel is build as a tree structure out of EObjects, with a root package as container of all the elements of the metamodel. The generator also has the ability to save the generated Ecore metamodel as an Ecore file. For this process, there are several different saving strategies available.

The whole extraction process is depicted in the following diagram:
![EME process flow](https://www.lucidchart.com/publicSegments/view/ec7cd225-86fd-443a-b959-c9ab297b9ece/image.png)

## Package structure
The projects main package `eme` contains five subpackages: `eme.parser`, `eme.model`, `eme.generator`, `eme.properties` and `eme.handler`. The packages `eme.parser`, `eme.model` and `eme.generator` contain the three key components which were explained before. The `eme.properties` package contains the classes for the management of the properties file. The package `eme.handler` contains the main handler, which allows using the project as a plugin for the Eclipse IDE and offers a simple dialog for choosing an input project.

To understand the different parts of the project, see the following pages: 

1. [Intermediate Model](https://github.com/tsaglam/EcoreMetamodelExtraction/wiki/1.-Intermediate-Model)

2. [Java Project Parser](https://github.com/tsaglam/EcoreMetamodelExtraction/wiki/2.-Parser)

3. [Ecore Metamodel Generator](https://github.com/tsaglam/EcoreMetamodelExtraction/wiki/3.-Generator)

4. [Saving Strategies](https://github.com/tsaglam/EcoreMetamodelExtraction/wiki/4.-Saving)

5. [Extraction Properties](https://github.com/tsaglam/EcoreMetamodelExtraction/wiki/5.-Properties)