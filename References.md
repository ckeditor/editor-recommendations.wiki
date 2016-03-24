Most of the drafts include two sections that are devoted to store references:

* [**References**](#references)
* [**Source of Figures**](#sources-of-figures)

## Rules

Every cited source should be described according to following template:

```
Author, <i>Title of resource</i>
```

If title of resource and author are not known, description of that resource could be used.

Reference should be also linked to proper resource.

The reference should be also linkable from other places in the draft. The best way to do it is to at empty link with `[id]` attribute inside list item. The pattern for that attribute will vary across different types of references.

Example:

```
1. <a id="ref1"></a>[`strong` element definition in HTML5 standard](http://www.w3.org/TR/html5/text-level-semantics.html#the-strong-element)
```

## References

That section is a numbered list of references used in other places of the draft. The [basic rules for bibliography](#rules) should be used to construct reference. 

To link the reference from inside the draft, use the following template (derived from Wikipedia convention):

```
Some content with reference<sup>[[1](#ref1)]</sup>.
```

The pattern for the link's `[id]` attribute is `ref<number>`.

## Sources of Figures

That section is a numbered list of sources of all figures used in other places of the draft. The [basic rules for bibliography](#rules) should be used to construct reference.

To link the figure with its source, use [proper figure markup](Figures).

The pattern for the link's `[id]` attribute is `fig-ref<number>`. 