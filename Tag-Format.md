Every tag follows the same format and looks similar to HTML and XML tags. Only the arguments are not based on HTML/XML syntax, to make parsing faster and efficient.

There are only three tag types. You can differaniate them by checking, where their `/` symbol is.

### Opening tags

- No `/` symbol
- Can have (multiple) arguments 

````xml
<TAG_NAME:ARGUMENT_1:ARGUMENT_2>
<!---    ^ Separates a tag or an argument from the next argument. -->
````

### Closing tags

- `/` symbol at the start
- No arguments

````xml
     </TAG_NAME>
<!--- ^ Indicates that the tag is closed. -->
````

### Directive tags

- `/` symbol at the end
- Can have (multiple) arguments
- "Closes" itself, doesn't need a close tag
- Implies an operation, action or insertion

````xml
<TAG_NAME/>
<!---    ^ Indicates that the tag is directive and implies an "operation" or action. -->
````