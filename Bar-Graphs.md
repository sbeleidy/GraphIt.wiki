Bar graphs are commonly used for displaying data in a simple way.   
You can create a bar graph using GraphIt by simply running the following command: `barGraphIt("data.csv")`

## The Data
The data for the bar graph should be a 2 column csv where the first column is the names of the bars and the second column is their respective values.

## The second parameter
The second parameter that allows for further customization of the graph is a JSON object. The following are the supported values and their defaults:

|Key|Type|Default| What it represents |
|---|----|-------|-------------------|
|w|Integer|500|Width in px |
|h|Integer|500|Height in px |
|where|String|"body"|HTML tag .class or #id where the graph should appear |
|dataValuesLessThanOne|Boolean|True|Whether the y axis should display as % or the numbers provided |
|margins|Array|[20,20,20,40]|Top, right, bottom, left margins |
|yLabel|String|"Values"|The label for the y axis |
|tickCount|Integer|10|The number of ticks on the y axis and grid if specified |

## Design Customization
The relevant SCSS variables for customizing bar graphs are the following:

####Colors
|Variable Name|Default| What it affects |
|-------------|-------|-----------------|
|$barcolor| #0288D1|The bars of the graph|
|$barHoverColor|#FF5722|The bars when hovered over|
|$axisColor|#212121|The axes' lines|
|$axisTextColor|#212121|The axes' text color|

#### Axis Labels
|Variable Name|Default| What it affects |
|-------------|-------|-----------------|
|$axisFont|sans-serif|The axis label fonts|
|$axisFontSize|0.8rem|The axis label font sizes|

#### Grid
|Variable Name|Default| What it affects |
|-------------|-------|-----------------|
$gridColor|$axisColor|The grid lines' color|
$gridOpacity|0.1| The opacity of the grid lines|
$gridIsDisplayed|true| Whether to display the grid lines|

#### Tooltip
|Variable Name|Default| What it affects |
|-------------|-------|-----------------|
$tooltipFont|sans-serif|The font for the tooltip|
$tooltipFontSize|0.7rem|The size of the font used in the tooltip|
$tooltipWidth|200px|The width of the tooltip|
$tooltipHeight|28px|The height of the tooltip|
$tooltipBorder|0|The tooltip's border|
$tooltipBackground|0|The background (color) of the tooltip|
$tooltipIsDisplayed|true|Whether to display the tooltip|
