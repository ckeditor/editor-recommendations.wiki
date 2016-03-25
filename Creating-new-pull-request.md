All changes to project should be done by preparing a pull request. There are few steps that will make your PR really good:

1. If you are proposing [new feature](Features#proposing-new-feature), use case or usability draft, first [create new issue](https://github.com/ckeditor/editor-recommendations/issues/new) according to linked advices. If you are proposing changes to existing  draft, you should also describe what and why you changed in the discussion for that draft. If you want to fix typo, just prepare pull request for it.
2. Fork editor's recommendations repository and create new branch. That branch should be named according to the following convention: `<draft-type>-<draft-url>`, e.g. if you are proposing new feature called "Christmas tree", your branch should be named `feature-christmas-tree`. The same rule apply to proposing any kind of changes to the existing drafts.
3. If you are creating new draft, you should use the proper template:
    * [feature's draft template](Features#draft-template)
    * [use case's draft](Use-cases#draft-template)
    * [usability feature's draft](Usability-features#draft-template)
4. Before submitting your pull request, you should check if it is rendered correctly. Editor recommendations use Github Pages with Jekyll to generate and display content, so you can [install them locally](https://help.github.com/articles/using-jekyll-with-pages/#installing-jekyll) to preview your changes.
5. If everything is OK, you can create pull request and wait for merging your changes.