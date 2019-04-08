# Gutenberg editor: the life of a request

- User visits WP admin - post-new or post-edit

## Serverside
- Admin functionality executes and if GTB is enabled
- WP loads edit-form-blocks 
	- which sets is_block_editor to true
	- removes emoji detection (!)
	- preloads common data from the API (has filter)
		- calls each preload URI 
		- builds a big array with preload data _which is mostly data about the current post_
		- wraps it into apiFetch - createPreloadingMiddleware
	- inlines JS for all blocks
		- which are taken from WP_Block_Type_Registry
			- which is where all the register_block_type calls add new blocks
			- and the WP code base plus plugins calls it for each block
	- enques GTB theme styles
	- locks post
	- define editor settings
	- enqueue TinyMCE
	 - themes can call enqueue_block_editor_assets to add theme specific CSS
	 - filters the editor settings
 - inline JS to initialize the block editor
	 - which wraps in _wpLoadBlockEditor a promise to execute initializeEditor from the edit-post package which dispatches setAvailableMetaBoxesLocation from core/edit-post.
		 _inlined JS is not yet added to the response_
- WP loads admin_header
	- which enqueues all GTB dependencies
	- with admin_enqueue_scripts
	- and admin print_scripts
	- in the header
	- also some default filters are called
		- of which wp_registered_block_scripts_and_styles enqueues styles for all registered blocks (bad name IMHO)
- back in edit-form-blocks
	- the div which will hold the editor is added
	- more header scripts are added
- WP loads admin_footer
	- where all the dependencies are loaded
		- by calling some default filters
			- like wp_default_packages which sets up WP scripts
			- called as a singleton in script-loader
			- and in other default filters
				_this is crazy someone should draw how these execute from a stack trace because in code it is impossible to keep track_
			- which eventually call WP Scripts do footer items
				- and this adds script links to all dependencies of GTB and WP (jquery, react, moment, etc.)
	- and some of the inlined JS from edit-form-blocks is added
		- with print_footer_scripts and print_late_styles
		- which includes _the editor boot script_ inlined in edit-form-blocks
- Response is sent, browser boots
## Clientside

- initializeEditor is a function in edit-post package 
- which calls register_core_blocks of block-library
- and then starts the render tree:

***
	- Editor of edit-post gets settings, postID, postType, InitialEdits
	  - StrictMode of React
	    - EditorProvider of edit-post
	    [ providers are all wrapped in RegistryProvider, 
	      and Provide to RegistryConsumer ]
	    [ this is where the_content is parsed into blocks:
	      the_content is initialEdits for the Editor and
	      it is the core/editor Store which calls 
	      parse aka parseWithGrammar when the setupEditor action is invoked ]
	      - BlockEditorProvider of editor
	        - SlotFillProvider of components
	          - DropZoneProvider
	            - Provider
	              - ErrorBoundary of React
	              - PostLockedModal
	              - ReusableBlocksButtons
	              - Layout
	                - FocusReturnProvider
	                  - FullScreen
	                  - BrowserURL
	                  - UnsavedChanges
	                  - AutosaveMonitor
	                  - Header
	                  - EditorNotices dismissable
	                  - EditorNotices fixed
	                  - EditorModeKBD
	                  - KBD help modal
	                  - Manage Blocks
	                  - Post Publish Panel
	                    - SettingsSidebar
	                    - Sidebar.Slot (see SlotFillProvider and React Portals)
	                  - Options
	                    - Text
	                    - VisualEditor
	                      - BlockSelectionClearer
	                      - VisualEditorKBD
	                      - MultiSelectScroll
	                      - WritingFlow (tabs, focus)
	                        - ObserveTyping
	                          - CopyHandler
	                            - PostTitle
	                            - BlockList
	                              - AsyncModeProvider (?)
	                              - _for each Block in Post_:
	                                - BlockListBlock (clientID)
	                                  - HoverArea
	                                    - IgnoreNestedEvents
	                                      - CrashBoundary
	                                        - BlockEdit
	                                          - BlockEditContextProvider
	                                            - *BLOCK! (edit or save) Finally here we have the block thing editable and all*
	   	 
React reminds me of SOAP and the huge nested calls it produced.