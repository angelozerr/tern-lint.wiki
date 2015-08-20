# Validation JSDoc

[tern-lint](https://github.com/angelozerr/tern-lint) is able to use JSDoc annotations to validate your annotated JavaScript files : 

![Type mismatch by using JSDoc](images/CodeMirrorAddon_TypeMismatchByUsingJSDoc.png)

## Requirement

To use JSDoc annotations , your `.tern-project` must declare `doc_comment` with `strong` option : 

```json
{
  "libs": ["ecma5","browser"],
  "plugins": {
    "doc_comment":{"strong": true},
    "lint": {}
  }
}
```

## Features

### Simple

![Type mismatch by using JSDoc](images/CodeMirrorAddon_TypeMismatchByUsingJSDoc.png)

### Array

![Invalid item by using JSDoc](images/CodeMirrorAddon_InvalidItemArrayByUsingJSDoc.png)

### @returns

![@returns of JSDoc](images/CodeMirrorAddon_JSDocReturns.png)