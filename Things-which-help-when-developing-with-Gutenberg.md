They say you don't really need to know React, but you do, especially if you want to do anything more complex than move similar code around or play with a tutorial block. Especially, contributing to the Gutenberg project requires at least awareness of these themes from the advanced section of React.

React Contexts
https://reactjs.org/docs/context.html

They are extensively used to offer access to various state across components. WP Element exports the exact react createContext functionality.

React Portals
https://reactjs.org/docs/portals.html

There is a wrapper of the Portals functionality called SlotFill and it is used by Gutenberg for things such as defining Block Sidebar Controls in the block render functions but rendering them in the Sidebar.

HOC
https://reactjs.org/docs/higher-order-components.html

There is an impressive amount of HOCs available and most of GTB works because of intensive wrapping in HOCs: access to data at component level - WP Data with* methods, understanding contexts and providers and how data flows 
 - registry* and also the inner workings of the editor.

Things to note:

1. The WP codebase is littered with register_block_type calls and plugins which add blocks simply add more register_block_type calls
2. There is a huge amount of wrapping and nesting b/c in React abiding FP principles you always use a function to solve anything, and since components are functions, then you just wrap the content in your problem solved component/function which doesn't output anything, just passes down the solved problem.
3. I don't think VUE or another framework would be able to support an editor with such a simple extensibility API 
4. The simplicity creates a huge vocabulary which is specific to React, not JS! E.g. looking how the Gutenberg SPA gets to finally rendering a Block component, I looked at all kinds of components, all named like ... reasonably, when suddenly I found:

`return createPortal( children, slot.node );`

and I was like: "whaaa?, portal?" only to realise it is actually a React feature. You don't easily know which is custom Gutenberg code, WP package code and React code.

