## Getting started

### User Interface
Burp makes it possible for an extension to have a custom tab in the Burp UI. The user interface inside the tab is all contained in one container component
that is then passed to Burp the `ITab` interfaces `getUiComponent()` method. Creating and modifying this interface can be a real pain, which is why this repository
includes a helper class `UI` with custom methods for adding headings, labels and buttons to the ui of this extension. This way the interface is easy to modify.
The `getUiComponent()` implementation in `BurpExtender.java` only creates an instance of the `UI` class and uses the helper methods to construct the necessary ui.

~~For example if you want to add an extra button to the interface, you just call the `addButton()` method of the ui instance and implement the `call` method of the custom
`CallBack` interface also included in this repo.~~
*Above is deprecated, since Java 8 added lambda expression to handle cases just like this. Example code shows the proper way .*
**Example code:**
```
ui.addButton("Random button", true, () -> yourClass.method(yourParameter) );
```
**Arguments:**
1. Button text.
2. Whether or not to add a *"Success/failed"* label next to the button.
3. A lambda expression that defines the wanted callback method. The method should return a boolean value.
This boolean value is used to determine the state of the (optional) *"Success/failed"* label.

See the file `UI.java` for the other UI constructing methods.

### Custom Burp configuration
Burp uses json for its configuration files. You can export them directly from burp.
The `Configuration` class has one useful method for loading custom settings to burp from a `.json` string.
The easiest method to achieve this is as follows: Configure the settings you want in Burp and the export the settings file.
Then strip the settings file down to only include the preferred parts. Then copy the custom
`.json` settings file into the `res/` directory. Then you can use the static method `resourceToString()` from the `Util` together
with the `addConfiguration()` method from the `Configuration` class to read the contents of the file.
The `Configuration` constructor takes a callbacks object as its only argument. This callbacks object is obtained from Burp in the `registerExtenderCallbacks()`
implementation, and is accessible as `this.callbacks` in  the `BurpExtender` class.
Example:
Let's say you have file `res/example.json` with some configuration options for Burp. You can the use the following code to load it:
```
Configuration config = new Configuration(this.callbacks) // Get an instance of the Configuration class
String configJson = Util.resourceToString("example.json") // Obtain the json configuration string

config.addConfiguration(configJson);
```
The most obvious place to use this `addConfiguration()` in is to define it in the callback lambda. This is done in the
`getUiComponent()` method, which has the `config` object already instantiated. Therefore only the last line of the above code is needed.
Example:
```
//Explanation of what the button does
ui.addText("Load a settings from 'example.json' which is located inside the burpextender.jar file");

//Creates a button that loads a custom configuration when pressed
ui.addButton("Load custom config", true, () -> config.addConfiguration("example.json") );
```

For more examples on what can be done, examine the source files and read the official [Burp Extender API documentation](https://portswigger.net/burp/extender/api/index.html)