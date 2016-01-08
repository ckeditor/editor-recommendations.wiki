## Proposing new feature

If you think that our recommendations lack some feature, [go to issues](https://github.com/ckeditor/editor-recommendations/issues) and check if proposal similar to yours wasn't already rejected or is not being discussed at the moment. If there is such proposal, you can consider proposing changes to it instead of creating new one.

If there isn't any matching proposal, create the new issue and label it as a feature. New issue should contains following information:
* what feature you are proposing
* what HTML elements that feature could use
* what are the most common problems with its implementation or usability (the good idea is to link to some examples)

You can look at [issue for "Underline" feature](https://github.com/ckeditor/editor-recommendations/issues/4) to get an idea how it could look like.

You can also include pull request with some initial draft that will be merged with recommendations' repository when your proposal is accepted to be included.

## Proposing changes to existing draft

If you think that one of our drafts has some issues that should be fixed, go to the discussion page for it (find that feature on [the issues list](https://github.com/ckeditor/editor-recommendations/issues) or click the icon in the header of the draft) and join the discussion.

If you have written your ideas down or just want to fix a typo, don't be shy and create a new pull request with your proposal/fixes!

## Draft template

Editor recommendations use Github Pages and Jekyll to generate and display content, therefore content is created using [Markdown](https://help.github.com/articles/markdown-basics/). All features' drafts have the same template:

	---
	feature:
	  name: "Feature's name"
	  status: "Draft"
	  discussion: "http://link.to/discussion"

	layout: default
	---

	{% capture description %}

	Short description of that feature.

	{% endcapture %}

	{% capture ui %}

	 * UI: how does this feature look like in editor (e.g. it's a button)
	 * Title: name of the feature
	 * Keystroke: <kbd></kbd>

	{% endcapture %}

	{% capture markup %}

	What HTML element should be used for that feature with reference<sup> to specification and example.

	Example:
	```
	<bogus>Some</bogus> super feature.
	```

	{% endcapture %}

	{% capture implementation %}

	* List of other issues/notes about how that feature should be implemented in editors.

	{% endcapture %}

	{% capture notes %}

	Other notes.

	{% endcapture %}

	{% capture references %}

	1. <a id="ref1"></a>[`bogus` element definition in HTML8 standard](http://www.example.org/HTML8/bogus.html)

	{% endcapture %}

	{% include feature.html %}

As it can be seen, template is divided into sections by [Jekyll's includes](http://jekyllrb.com/docs/templates/#includes) and has [metadata section](http://jekyllrb.com/docs/frontmatter/) at the beginning.

### Metadata

* For every new feature its `status` must be `"Draft"`.
* `discussion` is a link to the issue connected with that feature.
* `layout` must be set to `default` (there is no other layouts at the moment).

### Description

Description is a very short summary of the feature, stating its role, e.g.
```
The **Bold** feature marks part of the text with strong importance.
```

### UI

UI section is usually a list that describes aspects of feature's UI:

* `UI` – general UI information, such as the icon, type (button, dialog, rich combo etc.), behaviour (ON/OFF feature, switch button group etc.)
* `Title` – the name of the feature in the editor's UI
* `Keystroke` – the keystroke for that feature, if any. **Note:** keystroke should be placed inside `kbd` tag

Example:

```
 * UI: ON/OFF feature, usually represented as switch button with "**B**" icon
 * Title: "Important" or Strong Importance"
 * Keystroke: <kbd>CTRL+B</kbd>
```

### Markup

This section describes how that feature should be generated in content, using HTML tags. It is advised to include some [references](#references) that confirms proper use of HTML element (e.g. link to element's definition in HTML5 specification or other W3C/WHATWG's documents). That section should also include an example.

Example:

	The `strong` element MUST be used to represent the **Bold** feature as it's intended to mark parts of content with extra importance<sup>[[1](#ref1)]</sup>.

	Example:

	```
	This page is about the <strong>Bold</strong> feature.
	```

### Implementation Concerns

That section contains information about known issues or matters worth noting while implementing that feature in editor (e.g. multiple ranges in Firefox). It is usually in a form of list. That section could include [references](#references) that point to external resources describing specified issue.

Example:

```
* The UI and keystroke are optimized for English language, therefore it MAY be considered to adjust them to the native language of users of the editor, eg. change keystroke to <kbd>CTRL+SHIFT+F</kbd> for German version of UI<sup>[[2](#ref2), [3](#ref3)]</sup>.
```

### Notes

That section contains other notes about the feature, e.g. alternative names.

Examples:

```
Although this feature SHOULD be called "Important" or "Strong Importance", for historical reasons users are used to the
"Bold" name. Therefore, for the benefit of learnability, this feature SHOULD be generally referenced as **Bold**.
```

### References

That section is a numbered list of references used in other places of draft. The basic rules for bibliography should be used to construct reference:

```
Author, _Title of resource_
```

If title of resource and author are not known, description of that resource could be used.

Reference should be also linked to proper resource.

The reference should be also linkable from other places in the draft. The best way to do it is to at empty link with `[id]` attribute inside list item.

Example:

```
1. <a id="ref1"></a>[`strong` element definition in HTML5 standard](http://www.w3.org/TR/html5/text-level-semantics.html#the-strong-element)
```

To place reference inside text, use link with superscript (Wikipedia convention):

```
Some content with reference<sup>[[1](#ref1)]</sup>.
```
