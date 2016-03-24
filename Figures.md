Figures are inserted via  [Jekyll's `{% include %}` tag](https://jekyllrb.com/docs/templates/#includes):

At the moment there is only one type of figure: thumbnail. It can be included into the draft using the following template:

```
{% include figure/thumbnail.html src="use_case/bogus/fig-1-thumbnail.png" full="use_case/bogus/fig-1.png" alt="An example of a simple figure." caption="A basic figure." %}
```

* `src` is the URL of the thumbnail image.
* `full` is the URL of the big image (it can be omitted). If that attribute is specified, the thumbnail is linked to the full image.
* `alt` is the `[alt]` attribute of the image (that should be created according to [HTML5 requirements for `[alt]` attribute](https://www.w3.org/TR/html5/embedded-content-0.html#alt)).
* `caption` is the caption for the thumbnail.

The caption will be preceded by following code:

```
<b>Fig. <number></b>
```

where `<number>` is the next natural number that later could be used to reference that figure inside ["Sources of Figures" section](References#sources-of-figures).