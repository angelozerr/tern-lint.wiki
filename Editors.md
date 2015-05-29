# Editors

Today several JavaScript editors supports [tern-lint](https://github.com/angelozerr/tern-lint) : 

## CodeMirror : 

Here a screenshot with tern lint and CodeMirror :

![CodeMirror & TernLint](https://github.com/angelozerr/tern-lint/wiki/images/CodeMirrorAddon_TernLintOverview.png)

## Eclipse :

If you are Eclipse user, you can use the tern lint.js too. See [Tern IDE & Validation](https://github.com/angelozerr/tern.java/wiki/Tern-Linter-Lint)

![Eclipse & TernLint](https://github.com/angelozerr/tern-lint/wiki/images/EclipseIDE_TernLintOverview.png)

## Emacs 

![Emacs & TernLint](https://camo.githubusercontent.com/a0aee78d66237ddc65e4ab1291ccbb496f52fd25/687474703a2f2f692e696d6775722e636f6d2f723335615244512e706e67)

See [tern-lint.el](https://github.com/katspaugh/tern-lint.el) for more information.

### Atom

![Atom & TernLint]
(https://camo.githubusercontent.com/2f6791e4df4362cdbaf3f3fff17db1af63f24314/687474703a2f2f7777772e746f626961732d73636875626572742e636f6d2f6769746875622f6769746875622d7465726e2d6c696e742e706e67)

See [atom-ternjs](https://github.com/tststs/atom-ternjs) for more information.

## Other editors

If you wish to integrate the tern lint with an editor (Vim, Sublime, etc), here the **JSON request** to post to the tern server : 

```json
{
 "query": {
  "type": "lint",
  "file": "test.js",
  "files": [
   {
    "name": "test.js",
    "text": "var elt = document.getElementByIdXXX('myId');",
    "type": "full"
   }
  ]
 }
}
```
	
and the **JSON response** of the tern server : 	

```json
{
 "messages": [
  {
   "message": "Unknow property 'getElementByIdXXX'",
   "from": 19,
   "to": 36,
   "severity": "warning"
  }
 ]
}
```