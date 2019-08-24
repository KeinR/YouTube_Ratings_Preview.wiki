# Settings
Access settings by going to YouTube and clicking on the extension icon. After saving your changes, you must re-load the page for them to take effect. Settings are stored locally, so they are not synced across devices and installations. If you mess up, simply click the button "Reset to default" to have all the fields filled out with the default, then click save.

## Disable auto-ratings
This essentially disables the script to where it will only run when you select a video using the context menu option. This is obviously not recommended, but if you have an extremely slow computer or just want to get the like ratio of certain videos, you should check this. For the majority of users though, it should remain un-checked.

## Custom styles
This enables custom styling of the displayed like-ratio data via the below rule set. It is important to note that this is more resource-intensive, ergo it's disabled by default. It adds something like ~30 more milliseconds to load.

## Rules
This is where you can specify the color-coding of the ratings as they're displayed.
By default, the setting is:

`>=0:darkred;>60:red;>80:yellow;>90:lightgreen;>95:green;>=99:[border: yellow 1px solid;];$:lightblue;`

When given to the script, this translates to:

0-60% = dark red,

60.1-80% = red,

80.1-90% = yellow,

90.1-95% = light green,

95.1-100% = green,

99-100% = yellow border,

not unavailable = light blue.

The reason not all of them are dark red is because the later arguments overwrite the earlier ones.

Breakdown of the syntax:

<**operator**><**value**>:<**style**>;

For **not available**, substitute both operator & value with "$". Not available refers to when the likes & dislikes aren't available, usually due to them being turned off by the video owner.

For **applying a color/style to all**, substitute both operator & value with "*". This will append a CSS STYLE to everything. To do colors you must use CSS. This will override the factory default (black bg, etc.), and will itself be overridden by any other style applied via the conventional rules.

**operator**: can be either "<", ">", "<=", ">=". Determines when to apply the _style_.

**value**: the percentage value (omit the percent sign "%").

**style**: what to do with the text. You can specify a [CSS color name](https://www.w3schools.com/cssref/css_colors.asp) (like above) or specify a HEX color if you want to simply change the color. However, if you are familiar with CSS, you can specify CSS in brackets []. Remember proper syntax! This is not recommended for the casual user.

**Note**: The global default is gray. So if you remove all specifications, the percentages will simply show up as gray. Also, syntax error detection is quite primitive, so you have to be careful with syntax.

And yes, **white space is indeed allowed.**

_Examples_:

Change color to blue when percent is above 60% but to yellow if it's above 80%:

`>60:blue;>80:yellow;`

Change color to pink except when percent is 60-70%, in which case change color to (HEX color) #3E7FA6:

`>=0:pink;>=60:#3E7FA6;>70:pink;`

Set color for when likes and dislikes are unavailable to (HEX color) #6F20B8:

`$:#6F20B8;`

Set a red border and a white background for when the percentage is at or below 30% (CSS):

`<=30:[border: 1px red solid;background-color: white];`

Append a purple dotted border to all, but override that with a solid border when rating is above 80%.

`*:[border: 1px purple dashed];>80:[border-style: solid];`