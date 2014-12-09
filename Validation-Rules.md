# Validation Rules

At first you can see test [run.js](https://github.com/angelozerr/tern.lint/blob/master/test/run.js) to see cases manages with tern [lint.js](https://github.com/angelozerr/tern.lint/blob/master/plugin/lint.js) plugin.

The following screenshots use [CodeMirror](http://codemirror.net/) as editor and the CodeMirror addon [tern-lint.js](https://github.com/angelozerr/tern.lint/blob/master/codemirror/addon/lint/tern-lint.js) to display validation markers coming from the tern [lint.js](https://github.com/angelozerr/tern.lint/blob/master/plugin/lint.js) plugin.

If you want to use tern [lint.js](https://github.com/angelozerr/tern.lint/blob/master/plugin/lint.js) plugin with other editor (like Eclipse IDE, Emacs, etc), please read [Integration](https://github.com/angelozerr/tern.lint/wiki/Integration) page.

## Property validation rules

### Unknown property

![CodeMirror & Unknown Property](images/CodeMirrorAddon_UnknownProperty.png)

### Property is not a function

![CodeMirror & Not a function](images/CodeMirrorAddon_NotAFunction.png)

## Identifier validation rules

### Unknown Identifier

![CodeMirror & Unknown Identifier](images/CodeMirrorAddon_UnknownIdentifier.png)

## Function argument rules

### Invalid argument

![CodeMirror & Invalid Argument](images/CodeMirrorAddon_InvalidArgument.png)

### Invalid Regular Expression

![CodeMirror & Invalid RegExp](images/CodeMirrorAddon_InvalidRegExp.png)

## Unused declaration validation rules

### Unused variable

![CodeMirror & Unused variable](images/CodeMirrorAddon_UnusedVariable.png)

### Unused function

![CodeMirror & Unused function](images/CodeMirrorAddon_UnusedFunction.png)
