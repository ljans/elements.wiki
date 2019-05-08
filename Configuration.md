It is possible to change the renderer settings using static class properties:

```javascript
Elements[key] = value;
```

Currently the following settings are possible:

Name | Description | Default
:-- | :-- | :--
open | Tag opening delimiter | `{{`
close | Tag closing delimiter | `}}`

You can also construct an instance of `Elements` with a configuration object:

```javascript
const instance = new Elements({
	open: '((',
	close: '))',
});

instance.render('Hello ((name))', {name: 'Alice'});
```

> Hello Alice
