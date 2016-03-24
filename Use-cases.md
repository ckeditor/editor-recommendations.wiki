## Proposing new use case

If you think that our recommendations lack a descrition of some common use case, [go to issues](https://github.com/ckeditor/editor-recommendations/issues) and check if proposal similar to yours wasn't already rejected or is not being discussed at the moment. If there is such proposal, you can consider proposing changes to it instead of creating new one.

If there isn't any matching proposal, create the new issue and label it as a "use case". New issue should contains following information:
* what this use case really is (the good idea is to also show it in the picture);
* what editor's features and usability features that use case could use (if there are already drafts for these features, include them);
* what additional information should be considered.

You can also include pull request with some initial draft that will be merged with recommendations' repository when your proposal is accepted to be included.

## Proposing changes to existing draft

If you think that one of our drafts has some issues that should be fixed, go to the discussion page for it (find that use case on [the issues list](https://github.com/ckeditor/editor-recommendations/issues) or click the icon in the header of the draft) and join the discussion.

If you have written your ideas down or just want to fix a typo, don't be shy and create a new pull request with your proposal/fixes!

## Draft template

Editor recommendations use Github Pages and Jekyll to generate and display content, therefore content is created using [Markdown](https://help.github.com/articles/markdown-basics/). All use cases' drafts have the same template:

	---
	case:
	  title: "Bogus"
	  status: "Draft"
	  discussion: "https://github.com/ckeditor/editor-recommendations/issues/666"

	layout: default
	---

	{% capture description %}
	Some short description of use case

	{% include thumbnail.html src="use_case/bogus/fig-1-thumbnail.png" full="use_case/bogus/fig-1.png" alt="An example of a simple figure." caption="<b>Fig. 1:</b> A basic figure." %}

	{% endcapture %}


	{% capture features %}

	* [Drafted feature]({{ site.baseurl }}/features/drafted.html)
	* Undrafted feature


	{% endcapture %}

	{% capture usability %}

	* [Drafted usability feature]({{ site.baseurl }}/usability/drafted.html)
	* Undrafted usability feature

	{% endcapture %}

	{% capture notes %}

	* Some additional notes.
	* More additional notes – with references<sup>[[1](#ref1)]]</sup>.

	{% endcapture %}

	{% capture images %}

	1. [Bogus page](https://www.example.net/example.png).

	{% endcapture %}

	{% capture references %}

	1. <a id="ref1"></a>[Bogus page](https://www.example.net).

	{% endcapture %}

	{% include use-case.html %}


As it can be seen, template is divided into sections by [Jekyll's includes](http://jekyllrb.com/docs/templates/#includes) and has [metadata section](http://jekyllrb.com/docs/frontmatter/) at the beginning.

### Metadata

* For every new use case its `status` must be `"Draft"`.
* `discussion` is a link to the issue connected with that use case.
* `layout` must be set to `default` (there is no other layouts at the moment).

### Description

Description is a very short summary of the use case, e.g.

```
The article is a form derived from newspaper.
```

Description usually includes one or more figures.

### Features

This section contains the simple list of all features that are likely to be used in the use case being described.

If there is no public draft for that feature, simply put it name as a separate list item:

```
* Christmas Tree
```

If there is a public draft for that feature, link to it:

```
* [Bold]({{ site.baseurl }}/features/bold.html)
```

Note that there is no address for the recommendations' site – it's replaced by `site.baseurl` variable.

### Usability Features

This section contains the simple list of all usability features that are likely to be used in the use case being described.

If there is no public draft for that feature, simply put it name as a separate list item:

```
* Christmas Tree
```

If there is a public draft for that feature, link to it:

```
* [Autoparagraphing]({{ site.baseurl }}/usability/enter-key.html#autoparagraphing)
```

Note that there is no address for the recommendations' site – it's replaced by `site.baseurl` variable.  

### Notes

That section contains other notes about the use case. It can contain references.

Example:

```
* Some private messages might require a subject line; this is, however, environment-specific. The subject line is intended to accurately summarise the content of the message.
```

### Sources of figures & references

That section contains [sources of figures](References#sources-of-figures) and [references](References#references) used in the draft.