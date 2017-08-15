# How to Use

## Classification
#### Manual Classification
You can classify glyphs by either clicking on an individual glyph or by drag selecting glyphs.
You can also use shift+click to create additional selections. You can then label glyphs by typing the name in the input box and pressing enter or clicking on 'Update'.

#### Automatic Classification
Once you have created a label for each type of symbol in the classifier, you can allow Gamera to automatically classify the rest of them by clicking the "Submit Corrections and Re-Classify" button. This will result in the window closing so the glyphs can be classified. Once the automatic process is finished, you can reopen the window and correct the output. You can also click on "Group Glyphs and Re-Classify", whose function is detailed in the grouping section.

### Naming conventions
When labelling glyphs you can create subclasses by adding '.' plus the subclass name to superclass. For example, if the class is 'neume', you could make subclasses by writing 'neume.punctum', 'neume.podatus', etc.

### Grouping
Sometimes the glyphs will be broken up into pieces. You can put the broken glyph back together by selecting the the glyph parts and clicking "Group All Selected."
If there are many such instances of broken glyphs, you can select "Group Glyphs and Re-Classify" to automatically reclassify glyphs instead of Submit. There are 5 options you can modify:
#### Grouping Function
#### Distance Threshold
#### Maximum Number of Parts per Group
#### Maximum Solvable Subgraph Size
#### Grouping Criterion

### Splitting
Sometimes a glyph will actually contain multiple glyphs that are touching. You can split a selected glyph into multiple glyphs by clicking on "Split".
There are 7 ways that you can choose to split:
#### Split x
#### Split x left
#### Split x right
#### Split x max
#### Split y
#### Split y bottom
#### Split y top

## Creating a Workflow
### Inputs
#### Features
#### Training Data

TODO
