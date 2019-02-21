When it comes to rendering, there are two important ways to reference data from within your template.


## Using object properties

You have already learned that you can assign data to [**tags**](tags) or [**sections**](sections) by passing an object to the renderer that has a property with the same name.

```javascript
Elements.render('{{message}}', {message: 'Hello, World!'});
```


## Using the local context

You can also assign the entire passed data using the _local context_ represented by a single dot (`.`) as tag name.

```javascript
Elements.render('{{.}}', 'Hello, World!');
```
