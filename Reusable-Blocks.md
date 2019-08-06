Block editor provider provides the block editor context which shares 
a registry object... which is a ... context basically but we call it a registry. So registry is context and providers work more or less like REACT's.

In the block editor provider at render we instance a ReusableBlocksButtons component.

ReusableBlocksButtons uses __experimentalBlockSettingsMenuPluginsExtension
to extend the block menu with 
ReusableBlockConvertButton and ReusableBlockDeleteButton

ReusableBlockConvertButton adds menu items which call a prop passed from withDispatch named onConvertToReusable.
convertBlockToReusable gives an opportunity for an onToggle observer to be used and also calls the convertBlockToReusable action, an alias for __experimentalConvertBlockToReusable. 

__experimentalConvertBlockToReusable is a store (editor package) action (store/actions.js) dispatching a CONVERT_BLOCK_TO_REUSABLE command that is mapped to an effect using the refx middleware handler.

The effects middleware is importing from a special effects/reusable-blocks file where CONVERT_BLOCK_TO_REUSABLE maps to a function convertBlockToReusable in that file.

convertBlockToReusable either gets the one currently selected block or creates a template from the selected group. After that the function dispatches receiveReusableBlocksAction and saveReusableBlock.

receiveReusableBlocksAction is an alias for __experimentalReceiveReusableBlocks an action that dispatches a RECEIVE_REUSABLE_BLOCKS command which is caught by an effect receiveReusableBlocks. This effect receiveReusableBlocks dispatches a receiveBlocks command from the block-editor store.

saveReusableBlock is an alias for __experimentalSaveReusableBlock and action which dispatches a SAVE_REUSABLE_BLOCK command which is mapped (caught) by another effect saveReusableBlocks (plural).

saveReusableBlocks is an effect which makes finally a post or put call to the api and creates or updates a reusable block CPT with the data from the block set.

Afterwards a SAVE_REUSABLE_BLOCK_SUCCESS command is dispatched which is caught in both the editor store (reusableBlocks reducer) and the block editor store in a "higher order reducer" withSaveReusableBlock.

Finally, we call createBlock which creates a core/block with a ref to the id of the CPT saved above.

The actual CPT is created at installation by some core code in wp-includes/post.php - create_initial_post_types function while the API is handled by a WP_REST_Blocks_Controller the editor to read, create, edit and delete reusable blocks. Blocks are stored as posts with the wp_block post type.

So many files. Such complex flow. So many steps. Absrtactions on top of libraries (e.g. registry), more libraries (e.g. refx) and how do I know why it is the way it is?