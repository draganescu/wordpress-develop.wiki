[Gutenberg handbook](https://wordpress.org/gutenberg/handbook/) is good for general information.
Although it is kept in sync with the codebase, navigating it is really not very intuitive.

A much better alternative is to read the Readme.md files in each package in the [Gutenberg repo](https://github.com/WordPress/gutenberg/).

These are notable:

*Editor architecture*
https://github.com/WordPress/gutenberg/tree/master/packages/editor

*WP abstraction on top of React*
https://github.com/WordPress/gutenberg/tree/master/packages/element

*WP data and core-data package to access state and the WP REST API*
https://github.com/WordPress/gutenberg/tree/master/packages/data
https://github.com/WordPress/gutenberg/tree/master/packages/core-data

*The difference between the block-editor package, a generic block editor and edit-post which is the WP specific implementation of the block editor*
https://github.com/WordPress/gutenberg/tree/master/packages/edit-post
https://github.com/WordPress/gutenberg/tree/master/packages/block-editor


Read this to get an immediate sense of how to work with data in Gutenberg, including API requests:

https://riad.blog/2018/06/07/efficient-client-data-management-for-wordpress-plugins/

All the tutorials I've found about Gutenberg assume this knowledge:

- Functional programming basics (flow, compose, pure etc)
- React intermediate
- Redux intermediate

If you have a vague idea about React/Redux and FP is a theory you remember from you CS general culture, you will get stuck very fast.

