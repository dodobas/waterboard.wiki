Refactoring:
-----

What and why?

code is outdated - code does not follow current web standards
unused code exists
no reusable code / code redundancy (functions, classes..)
Before adding new features current client side code needs to be updated.

During this action more knowledge will be acquired about the platform.



code style is outdated
### General:

1. move hardcoded lists, objects to config objects(e.g. assessment types)
1. remove unused functions, modules and libraries
1. move away from global scope
	- use namespaces
	- create main js module (namespace) named hcid
	
1. use jQuery for visual stuff, use vanilla for everything else
	- discuss replacing jQuery with vanilla (2nd - 3rd iteration)
	
### External Libraries:

1. combine leaflet custom controls into a module or class

### Markup:

1. for styling use scss / CSS, avoid using inline CSS
1. replace majority of backend partial templates with dynamic js
	1.  *.html template files in template folders
	2.  replace only partial templates (small / one liner)
	3.  leave form templates intact (for now)
	4.  main template view should return prepared tempalte


### Request / Ajax / Rest Handling



