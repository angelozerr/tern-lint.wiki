# Integration

## with CodeMirror : 

Here a screenshot with tern lint and CodeMirror :

![CodeMirror & TernLint](https://github.com/angelozerr/tern.lint/wiki/images/CodeMirrorAddon_TernLintOverview.png)

## with Eclipse :

If you are Eclipse user, you can use the tern lint.js too. See [Tern IDE & Validation](https://github.com/angelozerr/tern.java/wiki/Tern-&-Validation)

![Eclipse & TernLint](https://github.com/angelozerr/tern.lint/wiki/images/EclipseIDE_TernLintOverview.png)

## with Emacs 

![Emacs & TernLint](https://camo.githubusercontent.com/a0aee78d66237ddc65e4ab1291ccbb496f52fd25/687474703a2f2f692e696d6775722e636f6d2f723335615244512e706e67)

See [tern-lint.el](https://github.com/katspaugh/tern-lint.el) for more information.

## with other editor

If you wish to integrate the tern lint with an editor (vim, etc), here the **JSON request** to post to the tern server : 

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
	
and the **JSON response** of the tern server : 	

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

### JSON Request

#### lineCharPositions

### JSON Response