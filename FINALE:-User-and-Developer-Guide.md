


## Installation guide for Users: 
#### **Prerequisites**: 
FINALE has two parts, the HTML Generator and the WebApp. The HTML Generator converts G-Code to metadata in the form of JSONs, images etc. These are input to the WebApp which opens a web-based viewer for the files converted. 
-  Labview
- Browser: Google Chrome 
-  [npm](https://www.npmjs.com/get-npm)
-  [npm http-server](https://www.npmjs.com/package/http-server)
#### **Running FINALE:**
Follow these instructions to run the FINALE using http-server:
- Copy over the prebuilt zip file “build.zip” at \\in-ban-fs2\RD_new\LabVIEW\FINALE into desired location and extract the file.
- Converting the G-Code to JSON: 
   - Navigate to HTMLGenerator in the build folder. 

   - Open the VI for converting G-Code to JSON: 

        - Open Main.vi and enter 
           - Source directory/files: Absolute path to the source G-code file(s) or folders 
           - Destination directory: Absolute path to the destination directory. To view the files using http-server 
              make sure your destination is “/build/src”.  
Run Main.vi and press the “Convert” control button on the Front Panel. 
Follow the next option incase you have files to preload. Run the Main.vi and press the “Convert” control button on the Front Panel. 
        - If you have Files to preload: Open GeneratorUI-Advanced.vi and enter paths: 

             - Top level output path: the absolute path to “ /build/src ”  

             - Destination Folder(optional): the directory where you want your output to be relative to the top-level output path. 

             - File(s)/Folder to convert: the absolute path that has the source file(s)/Folder that you want to convert. 

             - Files to Preload(optional): Array of files you want to preload. If this is left empty it is same as running Main.vi . 

- Launching the WebApp: On cmd line navigate to /build directory and start the npm http-server as:  
`http-server`  
Screen shot of GeneratorUI-Advanced.vi with paths filled:
![Capturefrontpanel.PNG](/.attachments/Capturefrontpanel-9475edd4-a072-4322-8283-7b6cad21d9b3.PNG) 

## Installation guide for Developers: 
For people who would like to contribute to the code:
- Install :
  - Git
  - Browser: Google Chrome 
  - Package manager: npm. To install all other dependencies, install node.js along with which npm will be installed.
- Open cmd and 
`git clone https://rajneeshlakkundi.visualstudio.com/FINALE/_git/FINALE.typescript` 
- Install dependencies:
        `npm install`
- Build the repository:
`npm run build-release`
If you also want to run tests: 
`npm run build-debug` 
- To run FINALE follow directions in the User Guide section above.

## 	Contribution Guide:
If you want to contribute to the code create a Pull Request to merge to the master branch. We have a CI/CD pipeline that has two test-suites:
•	A HTML Generator test Suite 
•	A WebApp Test Suite 
We run these tests on all Pull Requests before accepting the PR.
 	If you want to run the test Suite locally the details are in the next section.

## Running tests locally
### HTML Generator test Suite:
 From the _/src/HTMLGenerator/testSuite_ run _sequencer.py_ which runs all the above test cases and generates a _/src/HTMLGenerator/testSuite/errorReport.json_ in case of an error in running the tests. For more information regarding the implementation and how to add tests go [here](/FINALE-Docs/Testing-the-HTML-Generator). For a complete review of the architecture of the test suite go [here](/FINALE-Docs/Testing-the-HTML-Generator).
### Web App test Suite:
The Web app test suite uses the jasmine-karma framework on typescript. So to run the tests, go to the Finale directory and run the command:
`npm run test`
	This results in an output error report in: _src/units.xml_.


