It is possible to change the renderer settings using static class properties:

```javascript
Elements[key] = value;
```

Currently the following settings are possible:

Name | Description | Default
:-- | :-- | :--
open | Tag opening delimiter | `{{`
close | Tag closing delimiter | `}}`

You can also construct an instance of `Elements` with a configuration object besides your template.

```javascript
const instance = new Elements(`
	Hello ((name))
`, {
	open: '((',
	close: '))',
});

instance.render({name: 'Alice'});
```

> Hello Alice

**Note:** The instance can be used to parse a single template multiple times with different data.
