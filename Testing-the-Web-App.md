## Summary:
This part of the test suite validates the WebApp part of FINALE. This forms the second part of FINALE test Suite. 

We have tests of the following type for the Webapp:
### 1. Model Tests:
Model is supposed to take a JSON file, and create a non persistent equivalent representation of the object. So tests here will be based on verifying the integrity of the model. Here each code will have to run the model parser and then check each individual objects.
###2. Design Tests:
Here the tests are based on the view- DOMs that are created from the model representation.
###3. Tree view tests:
Here the tests should validate the directory tree structure of the project Explorer.