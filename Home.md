### _Luniverse Elements_ is designed to split structure and content of Web Apps.

It achives this by replacing sequences in a predefined template with dynamic values.
Like in HTML, these sequences are called [**tags**](tags). They can stand for themselves or form [**sections**](sections) in pairs. The process of replacing tags and sections in a template with real data is called [**rendering**](rendering).

When imported, the class `Elements` provides a renderer. You can invoke it with a template and your data. The return value is the rendered template.

> _static_ render ( _string_ **template** , _mixed_ **data** ) : _string_

Learn how rendering works in detail by reading the articles listed in the table of contents.
