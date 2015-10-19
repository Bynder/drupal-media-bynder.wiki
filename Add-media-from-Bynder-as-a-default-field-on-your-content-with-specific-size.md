You can use this function to (always) add an image to a certain content type. A few examples would be: Every article as in a blog can have a picture of the author. Or a standard page always has to have a banner.

**Creates a call to the public Bynder function in /additional/, make sure this is properly configured or ask the Bynder support team.**

<ol>
	<li>Add a Style in Home » Administration » Configuration » Media.</li>
	<li>Add the 'Bynder custom resolution' effect and select a width and height smaller than the source image as it does not support upscaling. Make sure this is the only effect applied.</li>
	<li>Go to Home » Administration » Structure » Content types. Click 'manage fields' for the content type of your choice.</li>
	<li>Add a new field. Make sure 'field type' is set to 'Image' and 'widget' to 'media browser'.</li>
	<li>Click 'Save'. On the next page click 'Save field settings' again.</li>
	<li>Change 'Enabled browser plugins' to 'Bynder' only.</li>
	<li>Change 'Allowed URI schemes' to 'Bynder media' only.</li>
	<li>lick 'Save settings' once again.</li>
	<li>Go to Home » Administration » Structure » Content types.  Click 'manage display' for the content type you choose in step 3.</li>
	<li>Set format from '<Hidden>' to 'Image'.</li>
	<li>For your field (named in step 4) press the 'gear icon'.</li>
	<li>Change the 'Image style' to your image style, which you created in step step 1 & 2. If you look at the upper right corner, you will see you just edited this for the 'Default' view mode. You will need to repeat this step for the 'Full content' view mode as well.</li>
	<li>Now you can add new content. Go to Home » Add content. Add here new content of the type specified in step step 3.</li>
	<li>Scroll down and select an image by clicking the 'Browse' button under your added field name.
	<li>Now there should be an image provided by Bynder, with the size specified in step 2, on the content page.</li>
</ol>