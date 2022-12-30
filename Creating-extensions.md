### Step one:
Set up the extension's folder. Create a folder with the name of your extension inside your forum's extension's folder.<br/>
You can view the [default extensions](https://github.com/tormater/tormater-forum/tree/main/extensions) for an example.<br/>
Inside your newly created folder, create and fill out the `manifest.json` file. It should look like this:<br/>
```{"title": "Extension Name", "author": "Your Name (supports BBCode)", "readme": "Extension Description (supports BBCode)"}```<br/>
Next, create a file named `extension.php`. This is where your extension's code will go.
### Step two:
Use hooks to extend the software. Find a listener in the page you want to extend (and if there isn't one, you can make a pull request to add one), and use the `hook` function to hook your function into the listener. `hook("hookName","functionName");`
