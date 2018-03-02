## Prerequisites
To contribute your Custom Control library to UI5lab using the standard tools, you will need the following:
Tool	                         Where to get
npm	                         Node.js
GruntJS	                         gruntjs
BowerJS	                         Bower
grunt-openui5	package: npmjs / source code: GitHub

Seperate from this wiki, you can also follow these two blogs to create your own UI5Lab library and add it to UI5Lab:
* Create a UI5 Library for UI5Lab: [https://blogs.sap.com/2018/03/02/create-your-own-ui5-library-for-ui5lab/](https://blogs.sap.com/2018/03/02/create-your-own-ui5-library-for-ui5lab/)
* Add your UI5 Library to UI5Lab: [https://blogs.sap.com/2018/03/02/add-your-ui5-library-to-ui5lab/](https://blogs.sap.com/2018/03/02/add-your-ui5-library-to-ui5lab/)

## How to Start?
1. Get your Custom Control ready.
2. Edit your index.json
3. Generate Pull Request

### 1. Get your Custom Control ready
Custom controls need to follow a certain file and library structure to be integrated into UI5Lab.
This blog post describes all the steps in detail with a practical example:
[Custom Control 101 by @stermi](https://medium.com/@stermi/custom-control-101-sapui5-openui5-tipoftheday-customcontrol-fd51a85bbed3)

When you are ready with your control implementation you can add metadata to integrate it with UI5Lab browser. Each Custom Control library has its own index.json. This is a small file with descriptions about the Custom Control library. 

###  2. Edit your index.json
    {
        "the.library.namespace": {
            "icon": "a SAP-Icon e.g. sap-icon://database",
            "name": "the Library name",
            "description": "a short description",
            "source" : "a link to the source code on GitHub",
            "documentation": "a link to the documentation",
            "demo": "a link to the demonstration webpage",
            "license": "the license you chose for your Custom Control Library e.g. Apache 2.0",
            "version": 1.0,
            "content": {
                "Your First Custom Control": {
                    "id": "Custom Control ID",
                    "name": "Custom Control name",
                    "type": "control",
                    "version": 1.0,
                    "description": "a short description",
                    "samples": [
                        {
                            "id": "ID of first sample",
                            "name": "sample name 1",
                            "description": "a short sample description"
                        },
                        {
                            "id": "ID of second sample",
                            "name": "sample name 2",
                            "description": "a short sample description"
                        }
                    ]
                }
            }
        }
    }
"content" is a substructure describing 1 or more Custom Controls included in the Library.
Good examples are the index.json of published UI5lab Libraries like [UI5Lab-library-simple](https://github.com/UI5Lab/UI5Lab-library-simple/blob/master/test/ui5lab/geometry/index.json) or [openui5-qrcode](https://github.com/StErMi/openui5-qrcode/blob/master/test/index.json).

### 3. Generate a Pull Request
Once you are ready to publish your Custom Control Library, simply fork [https://github.com/UI5Lab/UI5Lab](https://github.com/UI5Lab/UI5Lab) and edit the libraries.json, package.json and combineProjects.js file. After that, create a Pull Request. And when this Pull Request is merged into the repository, a Travis job will automagically generate an updated version of UI5lab where your Library is now listed among all the other.

## Need help?
If you have questions or ideas, join our Slack Channel #UI5Lab.
