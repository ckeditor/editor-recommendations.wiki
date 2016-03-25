## Proposing new usability feature

If you think that our recommendations lack some usability feature, [go to issues](https://github.com/ckeditor/editor-recommendations/issues) and check if proposal similar to yours wasn't already rejected or is not being discussed at the moment. If there is such proposal, you can consider proposing changes to it instead of creating new one.

If there isn't any matching proposal, create the new issue and label it as a "usability". You can look at [issue for the <kbd>Enter</kbd> key behavior](https://github.com/ckeditor/editor-recommendations/issues/36) to get an idea how it could look like.

You can also include pull request with some initial draft that will be merged with recommendations' repository when your proposal is accepted to be included.

## Proposing changes to existing draft

If you think that one of our drafts has some issues that should be fixed, go to the discussion page for it (find that feature on [the issues list](https://github.com/ckeditor/editor-recommendations/issues) or click the icon in the header of the draft) and join the discussion.

If you have written your ideas down or just want to fix a typo, don't be shy and create a new pull request with your proposal/fixes!

## Draft template

Editor recommendations use Github Pages and Jekyll to generate and display content, therefore content is created using [Markdown](https://help.github.com/articles/markdown-basics/). All usability features drafts have the same template:

	---
	usability:
	  title: "Bogus"
	  status: "Draft"
	  discussion: "https://github.com/ckeditor/editor-recommendations/issues/666"

	layout: default
	---

	{% capture description %}

	Bogus is a nice usability feature that does nothing.

	{% endcapture %}

	{% capture expectations %}

	User expects that:

	* Bogus does nothing

	{% endcapture %}

	{% capture recommendations %}

	## Block context

	If the current selection position allow block context, bogus does nothing.

	## Non-block contexts

	If the current selection position does not allow block context, bogus does nothing.

	{% endcapture %}

	{% capture notes %}

	* The behavior of the bogus usability feature, defined above, SHOULD NOT be altered.

	{% endcapture %}

	{% capture references %}

	1. <a id="ref1"></a>[`bogus` element definition in HTML8 standard](http://www.example.org/HTML8/bogus.html)

	{% endcapture %}

	{% include usability.html %}


As it can be seen, template is divided into sections by [Jekyll's includes](http://jekyllrb.com/docs/templates/#includes) and has [metadata section](http://jekyllrb.com/docs/frontmatter/) at the beginning.

### Metadata

* For every new feature its `status` must be `"Draft"`.
* `discussion` is a link to the issue connected with that feature.
* `layout` must be set to `default` (there is no other layouts at the moment).

### Description

Description is a very short summary of the usability feature, e.g.

```
<kbd>Enter</kbd> key is used to insert a line break into the editable area. This default behavior could be altered by the context of current selection, type of the content or a modifier key pressed along the <kbd>Enter</kbd> key.
```

### Expectations

This section describes how the user interacts with the usability feature and/or how this feature is usually implemented, e.g:

```
User expects that:

* Pressing the <kbd>Enter</kbd> key would create a new block of text.
* Pressing the <kbd>Shift+Enter</kbd> combination would break a line of text without creating a new block of text.
* The default behavior, defined above, differs when the current selection is in non-paragraph context (e.g. inside heading or list).
```

### Recommendations

This section contains the actual recommendations with the detailed description how the usability feature should behave. It should be divided by proper headings, e.g.

```
## Non-block contexts

If the current selection position does not allow block context, pressing the <kbd>Enter</kbd> key or pressing the <kbd>Shift+Enter</kbd> combination MUST produce the new line break, by inserting the new `br` element<sup>[[2](#ref2)]</sup>.
```

This section could include [references](#references) that point to external resources describing specified issue.

### Notes

That section contains other notes about the usability feature, e.g.

```
* The behavior of the <kbd>Enter</kbd> key and the <kbd>Shift+Enter</kbd> combination, defined above, SHOULD NOT be altered.
```

### References

That section is a numbered list of [references](References#references) used in other places of the draft.
