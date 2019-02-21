You can render scalars by assigning them to a placeholder [**tag**](tags) in your template:

```javascript
Elements.render('Hello {{name}}', {name: 'Alice'});
```

> Hello Alice

Often a single object is not sufficient for holding all required data. Therefore, the passed object may contain other objects. Like usual, you can cascade through them using dots:

```javascript
Elements.render('I passed {{exam.name}} with {{exam.points}} points!', {
	exam: {
		name: 'Algebra',
		points: 48,
	},
});
```

> I passed Algebra with 48 points!

**Note:** You could also make use of a [**recursive section**](sections#recursive-sections):

```
{{#exam}}
	I passed {{name}} with {{points}} points!
{{/exam}}
```
