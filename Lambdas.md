Lambdas are functions passed to the renderer. If you assign a lambda to a section, it will be invoked with the sections content. The result will be used as replacement for the section.

```javascript
Elements.render(`
	Hello {{#modify}}my{{/modify}} world!
`, {
	modify: content => '<b>'+content.toUpperCase()+'</b>',
});
```

```html
Hello <b>MY</b> world!
```

You can also assign predefined functions or even class methods:

```javascript
class Numbers {
	static format(number) {
		return number + ([, 'st', 'nd', 'rd'][number] || 'th');
	}
}

Elements.render(`
	I am the {{#format}}2{{/format}}.
`, {
	format: Numbers.format,
});
```

> I am the 2nd.
