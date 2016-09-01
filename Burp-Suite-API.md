## Classpath
The extension requires the Burp Suite API to compile. The API is included in `lib/burp-api.jar`.
Make sure to add this file to your IDEs classpath or add it to the project as a library. The automatic build script adds this file to the `javac` classpath automatically.
## Updating
If new functionality is added to the Burp Extender APIs and it is needed in this extension, you must update the `burp-api.jar` file.
To update the API to a newer version, export the interface files from Burp Suite ( Extender -> APIs -> Save interface files ) to `burp-api/` and run the `build-api.bat`( Windows ) or `build-api.sh`( Linux/OS X ) script included in this repository.