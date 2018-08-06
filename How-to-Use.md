##### In order to use the Interactive Classifier, you must create a workflow on Rodan. More information on how to do so can be found on the [Creating an Interactive Classifier Rodan Workflow](https://github.com/DDMAL/Interactive-Classifier/wiki/Creating-an-Interactive-Classifier-Rodan-Workflow) page. More information can also be found in the [Gamera Docs](http://gamera.informatik.hsnr.de/docs/gamera-docs/). If you are interested in the standalone version, please look at [Gamera](http://gamera.informatik.hsnr.de/).

## Tutorial Video ##
**Note- clicking here will take you to a new page**
[[[images/video_preview.png]]](https://vimeo.com/251160139)

## The Interactive Classifier Interface
### Navigation bar
At the top is the navigation bar, which contains a dropdown menu and two buttons. The **Save** button allows you to save the current state of the classification process. The **Revert** button resets the classification to the very beginning, when the input files are imported.
[[images/IC_dropdown.png]]

Hovering over the dropdown menu displays three classifying options: Re-Classify, Group and Re-Classify, and Finalize. These are for the automatic classification stage, explained in [Automatic Classification](#classification).

[[images/IC_interface.png]]
### 1 - Glyph Counts
This panel displays the number of glyphs in the Classifier Glyphs region, the number of glyphs in the Glyph Table region, and the number of glyphs currently selected.

### 2 - Class Tree
This window is where all of the class names are listed, either user defined or extracted from the (optional) imported training glyphs and class names.

### 3 - Classifier Glyphs
This is where the training data is displayed. Both the glyphs manually classified by the user as well as the (optional) imported training glyphs.

### 4 - Glyph Edit / Class Edit
If you click on a glyph or glyphs, the glyph edit region appears. This is where you label the glyphs. Information about the glyph is also displayed. You can also split or delete the glyph. If you select multiple glyphs, the glyph multi edit will open, which allows grouping.

If you right-click on a class name, the class edit region appears. This allows you to rename or delete a class name.

### 5 - Glyph Table
This is where all of the page glyphs are displayed. The glyphs that need to be classified or have been automatically classified are in yellow, while the page glyphs that have been manually classified are in green.

### 6 - Image preview
This is where the original uploaded image is displayed. You can also select glyphs here by clicking and dragging the mouse over the glyphs.

#### Notes
To collapse or re-open the Classifier Glyphs pane, click the 'Classifier Glyphs' button at the top.\
To resize the panes, simply click and drag the resize button at their bottom right corner.

#### Zooming
You can change the size of the glyphs or preview image by clicking the zoom in and zoom out buttons.\
When the mouse is hovering over the preview image, you can press the '=' key to zoom in, '-' to zoom out.

# <a name="classification"></a>Classification
## Automatic Classification
Once you have created a label for each type of symbol in the classifier, you can allow Gamera to automatically classify the rest of them by clicking the **Re-Classify** button in the dropdown menu. This will result in the window closing so the glyphs can be classified. Once the automatic process is finished, you can reopen the window and correct the output. You can also click on **Group and Re-Classify**, whose function is detailed in [Grouping](#grouping). Automatic/unclassified glyphs are yellow.

## Manual Classification
### Selecting
You can select by either clicking on an individual glyph or by drag selecting glyphs, both in the glyph table and the preview image. You can also use shift+click to create additional selections.
[[images/glyph_select.gif]] [[images/drag_select.gif]]

### Labelling
You can then label glyphs by typing the name in the input box and pressing enter or clicking on **Update**, or clicking on an existing class name in the Class Tree region. Manually classified glyphs will turn green.\
If there is already an automatic classification stage, the glyphs will appear in a yellow box in the row of their closest matching class. To confirm that the automatic classification for certain glyphs is correct, select these glyphs and press Enter.

### Naming conventions
When labelling glyphs you can create subclasses by adding '.' plus the subclass name to the superclass. For example, if the class is 'neume', you could make subclasses by writing 'neume.punctum', 'neume.podatus', etc.

[[images/subclasses.png]]

If you are making a classifier that will eventually be used with Neon or Pitch Finding, you must follow the conventions detailed in the [Classifying Square Notes](https://github.com/DDMAL/Interactive-Classifier/wiki/Classifying-Square-Notes) section.

### Renaming a class
[[images/class_edit.png]]

When you right-click on a class name, the class edit pane will appear. To edit a class name, type in a new class and click **Update**. To remove a class name you no longer need, click **Delete Class**.

### <a name="grouping"></a>Grouping
Sometimes the glyphs will be broken up into pieces. You can put the broken glyph back together by selecting the the glyph parts and clicking "Group All Selected."
If there are many such instances of broken glyphs, you can select "Group Glyphs and Re-Classify" to automatically reclassify glyphs instead of "Submit Corrections and Re-Classify". There are 5 options you can modify:
#### Grouping Function
Tells if the glyphs are close enough to be considered for grouping.
Either **Bounding Box**, which uses the distance between the bounding boxes of two glyphs, or **Shaped**, which uses the distance between the black pixels of two glyphs.
#### Distance Threshold
The maximum distance between the components that the grouping function uses.
#### Maximum Number of Parts per Group
The maximum number of glyphs that can be grouped together as one glyph.
#### Maximum Solvable Subgraph Size
Potentially connected areas of the image.
#### Grouping Criterion
How grouping candidate are compared to each other.
Can be either **min**, which chooses groupings with the highest minimum confidence, or **avg**, which chooses groupings with the highest average confidence.

[[images/group_glyph.gif]]
### Splitting
Sometimes a glyph will actually contain multiple glyphs that are touching. You can split a selected glyph into multiple glyphs by clicking on "Split".
There are 7 ways that you can choose to split:
#### Split x
Splits a glyph vertically by finding a valley near the center. **Left** and **Right**, split glyphs vertically near the left and right.
#### Split x max
Splits a glyph vertically near the center by finding a peak near the center.
#### Split y
Splits an image horizontally near the center. **Top** and **Bottom**, split glyphs horizontally near the top and bottom.

More detailed information on splitting can be found in the [Gamera Docs](http://gamera.informatik.hsnr.de/docs/gamera-docs/segmentation.html#splitx)

### Deleting Glyphs
To delete a glyph you do not want, simply click on a glyph. In its glyph edit pane, click **Delete Glyph**.

## Finalizing
Once you are satisfied with how the glyphs are classified, you can click on **Finalize**. This will generate up to two GameraXML files - Training Data and Classified Glyphs, and one text file - Class Names, which you can find in the resources for the current Rodan project.

Training Data contains all the glyphs that you manually classified, plus the original (optional) imported training glyphs. Classified Glyphs contains all of the page glyphs, both manually and automatically classified. Class Names contains all the classes and subclasses in the class tree.