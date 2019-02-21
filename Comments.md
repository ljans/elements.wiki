Comment [**tags**](tags) can be used anywhere in your template. They are removed when the template is rendered, so they will not be visible in the result. They may have characters other than just letters in their name because they are not assigned to data.

```javascript
Elements.render('Hel{{! ignore me }}lo World!');
```

> Hello World!
