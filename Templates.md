# Templates

## Creating Templates

- Use Handlebars syntax (`{{variable}}`)
- Supported helpers: `capitalize`, `lowercase`, `multiply`, `join`, etc.

## Uploading Templates

- Use `/api/templates/upload` with a `.hbs` file.
- Field name: `templateFile`
- Optionally enable overwrite.

## Example Template

```handlebars
<h1>Invoice for {{client.name}}</h1>
<p>Total: {{totalAmount}}</p>