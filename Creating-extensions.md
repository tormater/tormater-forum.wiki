## Setting up your extension
Create a folder with the name of your extension in `/extensions/` You can view the [default extensions](https://github.com/tormater/tormater-forum/tree/main/extensions) for an example.<br/>
Create a `manifest.json` formatted like so:<br/>
```json
{
 "title": "Extension Name",
 "author": "Your Name (supports BBCode)",
 "readme": "Extension Description (supports BBCode)"
}
```
Next, create a file named `extension.php`. This is where your extension's code will go.
## Using hooks to extend the software
Find a listener in the page you want to extend (and if there isn't one, you can make a pull request to add one), and use the `hook` function to hook your function into the listener. 
```php
hook("hookName","functionName");
```
## Adding pages 
If your extension needs it's own custom pages, it's easy to set them in your extension.  
In `extension.php`, add a line of code like so:
```php
$pages["my_custom_page"] = "extensions/extension_name/my_custom_page.php";
```
This will register a page at `/my_custom_page`, that goes to your PHP file, `my_custom_page.php`.
