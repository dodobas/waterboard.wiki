* Remove unused client side libraries, includes and code [x]
* Move all client side code to `heathsites/` [x]
* Begin namespacing globals -> `WB` [x]
* Fix errors from moving files [x]
* Add base Url, view and template for the Report Table [x]

Refactoring:
-----

What and why?

* code is outdated - code does not follow current web standards
* unused code exists
* no reusable code / code redundancy (functions, classes..)

Before adding new features current client side code needs to be updated.

During this process more knowledge will be acquired about the platform and its code state.

### General:

1. use ES6
1. no build process in this initial phaze
1. focus on functional javascript part (logic not visual)
1. use jQuery for visual stuff, use vanilla for everything else
  - discuss replacing jQuery with vanilla (2nd - 3rd iteration)
1. move hardcoded lists, objects to config objects(e.g. assessment types)
1. remove unused functions, modules and libraries
1. move away from global scope
	- use namespaces
	- create main js module (namespace) named hcid
	
### External Libraries:

1. combine leaflet custom controls into a module or class
	1. can remove/add new control through config


### Markup:

1. for styling use scss / CSS, avoid using inline CSS
1. replace majority of backend partial templates with dynamic js
	1.  *.html template files in template folders
	2.  replace only partial templates (small / one liner)
	3.  leave form templates intact (for now)
	4.  main template view should return prepared tempalte


### Request / Ajax / Rest Handling



error handling / notifications


Page Elements:
---


#### Navigation Bar

	+------+------+----+-----+----+---------+---------+
	| Logo | Home | Wb | Rep |    | Profile | Log out |
	+------+------+----+-----+----+---------+---------+
	
- home [link]
- waterboard [link]
- reports [link]
- profile [dropdown]
	- update profile [link]
	- change password [link]
	- admin page [link]
- logout [link]

#### Collapsible SideBar

#### Dashboard

	+---------------------------------------+
	| <             Dashboard     [rst all] |
	+---------------------------------------+
	|                   |  header     [btn] |
	|                   +-------------------+
	|     info          |                   |
	|                   | line chart        |
	|                   |                   |
	+-------------------+-------------------+
	|  cntry      [btn] |  captor     [btn] |
	+-------------------+-------------------+
	|                   |                   |
	| pie chart         | pie chart         |
	|                   |                   |
	+-------------------+-------------------+
	|  [drop]   [search by neame]     [btn] |
	+-------------------+-------------------+
	|                                       |
	|                 line chart            |
	|                                       |
	+-------------------+-------------------+

#### Charts
Chart Holder With Header and Action Button

Leaflet Map
- zoom in button
- zoom out button
- Circle Drawing Tool
- Polygon Drawing Tool
- Line Drawing Tool
- Icons
- layer selector

Accordion
Form and Form Fields