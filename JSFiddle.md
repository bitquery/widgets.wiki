# JSFiddle displaying widgets

You can use excellent [JSFiddle](https://jsfiddle.net/) tool to create, modify and play with bitquery widgets.

## Examples

* [Display monthly transfers in network](https://jsfiddle.net/bitquery/erk9v6px/)
* [Display monthly transfers of address](https://jsfiddle.net/bitquery/tnxje8km/)
* [Table of trades for an address in dark mode](https://jsfiddle.net/bitquery/Leoaxcpm/)


## Load resources

First you have to load widgets CSS and JS. This is done in a left pane of [JSFiddle](https://jsfiddle.net/) using plus sign under Resources:

![JSFiddle Resources](images/jsfiddle-resources.png)

CSS and JS are entered independently as 2 resources:

```
https://cdn.jsdelivr.net/gh/bitquery/widgets@v1.0/dist/assets/css/widgets.css
https://cdn.jsdelivr.net/gh/bitquery/widgets@v1.0/dist/widgets.js
```

Note that the version ( @v1.0 ) may change in the future!

As a result you will get the following information:

![JSFiddle Resources](images/jsfiddle-resources2.png)

For some widgets the bootstrap will help to display the widgets better, so optionally load CSS
```
https://stackpath.bootstrapcdn.com/bootstrap/4.4.1/css/bootstrap.min.css
```
Or other 4.X latest from the page [Bootstrap download](https://getbootstrap.com/docs/4.4/getting-started/download/)

## Javascript

Javascript is copying directly from the widget, look [Embedding widgets](Embedding) for details.

## HTML

This is one line of `<div>` with widget container, also copied from the widget JS code.
Name of container varies from widget to widget, but you can modify it assuming that you also change the HTML selector on Javascript code.

## Press Run

Press Run and get the result.
