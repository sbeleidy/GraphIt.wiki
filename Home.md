##Welcome to the GraphIt wiki!

GraphIt is built using D3.js and by following @mbostock's tutorial for D3.js. It uses the tutorials to understand D3.js but abstracts the variables so they can be accessed and modified easily. This gives GraphIt the capability to easily graph your data.

## Usage
The general structure of GraphIt is to use a single function to create your graphs. For example, `barGraphIt("data.csv")`.  

The function requires only one parameter which is the location of your data. It also takes a second parameter that is a JSON object. Each graph may have its own available options for the second parameter and these are covered on each graph's page.  

GraphIt currently supports the following graphs:  
[Bar Graphs](Bar Graphs)  
[Scatter Plots](Scatter Plots)  

## Installation

`bower install graphit`

## SCSS / CSS
GraphIt works best when your site or app uses [SCSS](http://sass-lang.com/). You can edit the _settings.scss file to customize and theme your graphs. This is covered in more depth at the [design settings](Design Settings) page. Then you can compile the code into your graphit.css file and import that to your pages to use them. 

If you don't work with SCSS that's fine too. You can simply copy the graphit.css file and import it in your site. Customization may take some more time with CSS though but you can edit the colors directly in the CSS.