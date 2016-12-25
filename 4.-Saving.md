## Saving Ecore metamodels to Ecore files
The project supports four different saving strategies. All of them implement the Interface AbstractSavingStrategy, which allows adding additional Interfaces. The four basic saving strategies are:
* Saving into the same project where the metamodel was extracted from
* Saving into a newly created project named similarly to the source project
* Saving into a specific output project
* Saving to a specific user given path

### Adding Saving Strategies
TODO