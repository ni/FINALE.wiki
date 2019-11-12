## Testing Infrastructure:
## **1. HTML Generator:**

### **1.1 Implementation:**
The implementation has the following workflow:

- The <em> sequencer.py </em> is the Sequencing function. It walks through the <em> src/HTMLGenerator/testSuite/tests/enabled </em> directory which has JSON files for each test case. Each of the JSON files has
  - input file path, 
  - preloaded file path, 
  - output file path among other things.

- With these file paths <em> sequencer.py </em> calls <em> converter.py </em>. Then <em> converter.py </em> calls <em> Converter.vi </em> which is a wrapper that calls the HTMLGenerator (<em>GeneratorUI-Advanced.vi</em>). HTMLGenerator converts the given G Code to JSON format and generates connpane.png, description.txt etc. in a temporary directory. 

- The <em> sequencer.py </em> then calls the <em> asserter.py </em> which performs following comparisons:
  - Compares the objects in the JSON file: file.json
  - Compares the objects in the JSON file: metadata.json
  - Compares the description.txt file
  - Checks for the existence of all the image paths (connpane.png, block diagram images etc. ,)


#### **File/Folder structure of testSuite:**
 <em> testSuite </em> has following files/folders: 
   - <em> sequencer.py </em> : Sequencer that walks the <em> src/HTMLGenerator/testSuite/tests/enabled </em> directory and calls the <em> converter.py </em> and <em> asserter.py </em>
   
   - <em> converter.py </em> : Calls into the wrapper <em> Converter.vi </em> to generate output(json's, images etc.,) for testCases. It reads input, preloaded and output file path from inputFiles.json .
   - <em> asserter.py </em> : Performs the task of validating the files at paths mentioned in JSON files present in <em> testSuite/tests/enabled </em> directory. Based on the file type it performs different tests.

  - <em> testAssets </em>: Each file/folder within this folder is input to the test-suite and will be converted to JSON every time <em> Converter.vi </em> is run. More details are provided below.

- <em> tests </em>:  Contains two folders: <em> enabled </em> and <em> disabled </em> . All the test cases that are to be run are in the <em> enabled </em> folder. Test cases that shouldn't run will be moved to the <em> disabled </em> folder. Each JSON file within this folder is input to the <em> sequencer.py</em>.


 - <em> referenceAssets: </em> HTML generator (GeneratorUI-Advanced.vi) is run for each test cases in <em> src/tests </em>. This output is considered to be the reference against which the test results are compared at every test run.



 ####  testAssets:
This is the folder which contains all the test cases. The path to each of these test cases are mentioned as "inputPath" in <em> HTMLGenerator/testSuite/tests </em> JSON files. The sequencer then uses this path every time it calls the <em> Converter.vi </em> .

 #### tests:
This folder contains a separate JSON file for each test case. The <em> sequencer.py </em> reads the input, output and preloaded path in these JSON files to call the HTML Generator. The test-suite reads the files in the <em>enabled</em> folder and asserts that the generated files (metadata.json, description.txt, etc.) are valid. Tests that shouldn't run will be moved to the disabled folder.
We have tests for following test cases:
For testing the <b> File Type </b> and<b> Folder Structure</b>:
1. Empty VI
1. Standalone VI
1. VI within a folder
1. LVClass
1. Ctl(control) file
1. LVProj
1. Standalone LVProj
1. Poly VI
1. Dynamic Dispatch
1. Nested folder structure
1. LLB

For testing the <b> Object Type: </b>
1. Case structure
1. Nested Case Structure
1. Event structure
1. Stack sequence
1. Flat sequence structure
1. SubVI
1. Function node
1. Enum
1. Tab Control
1. Static VI Reference
1. Diagram disable structure
1. For loop
1. While loop

The following is a format of these JSON files:
``` JSON
{
  "topPath": "--contains the path to folder where the output should be generated",
  "inputPath": "--contains name of input test case file/folder",
  "outputPath": "--contains the path of the output test case folder. The outputPath relative to topPath is used to build the path where the output is generated",
  "preloadedFiles": "--contains the path to all the files that are to be preloaded", 
  "expectedOutput":[
     { 
       "expectedPath": "Contains the path where we expect the output to be generated relative to the temporary director",
       "expectedContent": "Contains the path to the reference assets file whose content we use to compare the file at expectedPath".
     },

  ]    
}
```
All specified paths are relative.


**Note:** The reference testAssets are generated with,
          - topPath that includes r"\referenceAssets" relative to the '\src'
          - inputPath that includes path relative to '\src'
          - outputPath that includes path relative to r"\referenceAssets". 
So while writing new JSON tests same should be followed.



### **1.2 Generating new test Cases/Assets :**
To generate new reference test assets:

- Add your file(s)/folder(s) that has G-Code to the _src/testAssets_ directory.
- Create a JSON file in <em> HTMLGenerator/testSuite/tests/enabled </em> folder that has the paths: input path, output path, preloaded files.

- To call:
Run the _build/HTMLGenerator/GeneratorUI-Advanced.vi_ with:
    - Top level output directory: Absolute path to src/referenceAssets
    - Destination directory(optional): Folder in referenceAssets where you want to store the reference to be created.
    - File(s)/Folder to convert: The Absolute path that has the source file(s)/Folder in src/testAssets that you want to convert.


### How the test-Suite runs:
* Run the <em>sequencer.py</em> located in the /src/HTMLGenerator/testSuite folder. 
* <em>sequencer.py</em> walks the "tests" directory and calls the <em>converter.py</em> with each test case and corresponding paths to convert source file/folder(s) using <em>Converter.vi</em>. A temporary directory is created into which the <em>Converter.vi</em> writes the output.
* <em>converter.py</em> then calls asserter to perform comparision of src/referenceAssets and the files generated in the temporary directory as mentioned in the expectedPath and expectedContent paths in the test case(json files).

* <em>asserter.py</em> performs following comparisons:
  * Compares the objects in the JSON file: <em>file.json </em>
  * Compares the objects in the JSON file: <em>metadata.json </em>
  * Compares the <em> description.txt </em> file
  * Checks for the existence of all the image paths


## **2. Webapp:**

### **2.1 Implementation:**
The implementation has for webapp testSuite currently has following tests:
**2.1.1 Model Tests**: 
  For each of the tests mentioned below the type of model is validated by generating the model using generateModel() are:
   - _DiagramModelTestSuite_ : This tests the filtered "Diagram" type of the model.
   - _DynamicDispatchModelTestSuite_ : This tests the filtered  "DynamicDispatchSubVI" type of the model.
   - _EnumModelTestSuite_ : This tests the filtered "Enum" type of the model.
   - _FlatSequenceFrameModelTestSuite_ : This tests the filtered "FlatSequenceFrame" type of the model.
   - _FlatSequenceModelTestSuite_ : This tests the filtered "FlatSequence" type of the model.
   - _FunctionModelTestSuite_ : This tests the filtered "Function" type of the model.
   - _LVClassModelTestSuite_ : This tests the filtered "Folder" and "File" type of the model created for json's created using .lvclass testAsset.
   - _MultiFrameStructureModelTestSuite_ : This tests the filtered "MultiFrameStructure" type of the model.
   - _NIDocumentModelTestSuite_ : This tests ensure that the ID, Type, Components and origin Path of the json object- NIDocument and the generated model match.
   - _PolymorphicVIModelTestSuite_ : This tests the model generated for polyVI along with the json object for matching ID and components.
   - _StructureModelTestSuite_ :  This tests the filtered "Structure" type of the model.
   - _SubVIModelTestSuite_ : This tests the filtered "SubVI" type of the model.
   - _TabControlModelTestSuite_ : This tests the filtered "TabControl" type of the model.

**2.1.2 Design Tests**:
 For each of the tests mentioned below the DOM generated using getHTMLDOM() method is validating against the of model generated using generateModel() are:
- _DiagramDesignTestSuite_: Model and DOM generated are filtered by type "Diagram" and their components are compared.
- _DynamicDispatchDesignTestSuite_: Model and DOM generated filtered by type "DynamicDispatchSubVI" and their components are compared.
- _EnumDesignTestSuite_:  Model and DOM generated filtered by type "Enum" and their components are compared.
- _FlatSequenceDesignTestSuite_: Model and DOM generated filtered by type "FlatSequence" and their components are compared.
- _FlatSequenceFrameDesignTestSuite_: Model and DOM generated filtered by type "FlatSequenceFrame" and their components are compared.
- _FunctionDesignTestSuite_: Model and DOM generated filtered by type "Function" and their components are compared.
- _LVClassDesignTestSuite_: This creates a new "LVClass" _model_ and compares it against the DOM created for both file(s) and folder(s) of the lvclass.
- _MultiFrameStrutureDesignTestSuite_: Model and DOM generated filtered by type "MultiFrameStructure" and their components are compared.
- _PolymorphicVIDesignTestSuite_: This creates a new "PolymorphicVI" _model_ and compares it against the DOM created.
- _StructureDesignTestSuite_: Model and DOM generated filtered by type "Structure" and their components are compared.
- _SubVIDesignTestSuite_: Model and DOM generated filtered by type "SubVI" and their components are compared.
- _TabControlDesignTestSuite_: Model and DOM generated filtered by type "TabControl" and their components are compared.

**2.1.2 Tree view Tests**:
- _fileStructureTestSuite_: This tests if the "file.json" file generated has the desired components and key-value pairs 
- _renderJSONTestSuite_: This tests that the JSON and the treeview generated for project explorer match for a given directory.
