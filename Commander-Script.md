# About
Commander script built to expose C# functions as simple instructions
made to be similar to Batch script as it will provide a GUI solution for those who need to make their scripts more easy to use.

# Contents
- Structure
- Constants
- Directives
- Tricks
- Commands


## Structure
Commander use similar structure to Windows CMD with few differences:

`command parm1;, param2;, param3`

as you can see when you have more than parameter you have to divide them with '**;,**' except for the last one

some commands able to run other commands inline

So when the command contains another **(internal command)** the structure will be like:

`command parm1;, (internal command);, param2`

also you noticed that we added the internal command between '**(...)**'

<br/>

### Commands with custom ID

If the command defined with custom ID, the ID should be like:

`command [customID];, param1;, param2`

the reason you should add ID between '**[...]**' is to prevent the **ID** from getting replaced by it's value during the compiling, but if you want to use it's value you can place it anywhere you want without brackets.

<br/>

### Command with custom timeout

When you see timeout parameter. means you have to enter the value in **millisecond**

1 Second ~ 1000 millisecond


<br/>

## Script Extension

use **.wutc** for commander scripts or **.wutz** for script bundle


<br/>

## Script Comments

You can add comments inside your script like any other language

`//Comment`

`--Comment`

`/*Comment*/`

`::Comment (like in Batch)`

`#Comment (like in PowerShell)`
