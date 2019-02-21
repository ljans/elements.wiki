Instead of passing an object with properties to the renderer, you can also use other types of data.

### Scalars

If you pass a scalar directly to the renderer, it can only be referenced using the _local context_:

```javascript
Elements.render('A {{.}} C', 'B');
```

> A B C

### Arrays

When an array is passed directly to the renderer, the whole template will be repeated and rendered for each item in the array. Like usual, the items can be scalars or other types of data.

```javascript
Elements.render('<a href="#{{.}}">{{.}}</a>', ['top', 'bottom']);
```

```html
<a href="#top">top</a>
<a href="#bottom">bottom</a>
```

### Classes

Class instances behave like objects, so they can also be used for rendering:

```javascript
class Test {
	get value() { return 'world'; }
	alter(text) { return text.toUpperCase(); }
}

Elements.render('{{#alter}}Hello{{/alter}} {{value}}!', new Test());
```

> HELLO world!
