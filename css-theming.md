To document how to keep the platform themes easily maintainable.

## Variables

All colours need to be defined in the theme json files. When creating new variables for attributes, please allow as much room for redefinition as possible. For e.g. for a `box-shadow`, defining the entire box shadow by variable is more useful than just defining the colour. 

```` CSS
$foo-box-shadow: 0 1px 0 0 #000
box-shadow: $foo-box-shadow
````

beats

```` CSS
$foo-box-shadow-color: #000
box-shadow: 0 1px 0 0 $foo-box-shadow-color
````

Similarly for backgrounds, put the specifics into the variable. The light and dark treatments are fairly widely divergent, and for this reason the variables need to be as versatile as possible.

```` CSS
$bar-background: linear-gradient(to bottom, #fc0, #0cf)
background: $bar-background
````

beats

```` CSS
$bar-background-color-top: #fc0
$bar-background-color-bottom: #0cf
background: linear-gradient(to bottom, $bar-background-color-top, $bar-background-color-bottom)
````

Etc etc.
