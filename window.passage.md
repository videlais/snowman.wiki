# Properties

*id* is a property of the *window.passage* global JavaScript variable created by Snowman.

**Name**: id

**Type**: Number

**Description**: The numeric ID of the passage.

***

*name* is a property of the *window.passage* global JavaScript variable created by Snowman.

**Name**: name

**Type**: String

**Description**: The name of the passage.

***

*tags* is a property of the *window.passage* global JavaScript variable created by Snowman.

**Name**: *tags*

**Type**: Array

**Description**: The tags of the passage.

***

*source* is a property of the *window.passage* global JavaScript variable created by Snowman.

**Name**: source

**Type**: String

**Description**: The passage source code.

***

# Functions

*render()* is a function of the *window.passage* global JavaScript variable created by Snowman.

**Name:** *render()*

**Parameters:** {String} Source

**Return Type:** {String} HTML source	

**Description:** Returns an HTML-rendered version of the passage's source. This first runs the source code through the Underscore template parser, then runs the result through a Markdown renderer, and then finally converts bracketed links to passage links.
