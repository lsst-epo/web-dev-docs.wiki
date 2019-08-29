A [Prettier](https://prettier.io/) config lives in the root of your project and is named `.prettierrc`.  Prettier can be used on its own or in tandem with other linters like stylelint and eslint. Prettier is typically used to handle only formatting (as opposed to defining language-specific best practices or standards).

A Prettier config might be as simple as:

```
{
  "singleQuote": true,
  "trailingComma": "es5"
}
```