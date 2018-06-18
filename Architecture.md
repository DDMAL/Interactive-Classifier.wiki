## Introduction

The Interactive Classifier is an "Interactive Job" within Rodan.

The Interactive Classifier has two stages:

1. **Automatic Classification:**
During this stage, Gamera attempts to classify every glyph.
Gamera uses human-classified glyphs as training data.  Gamera loops through the remaining glyphs and guesses which class each glyph belongs to.
Each of these guesses has a "confidence" rating.

2. **Manual Correction:**
This stage launches a browser window running a client-side JavaScript application.
In this application, the user uses a GUI interface to make manual changes to the glyph classifications.

It's important to note that the user controls how many iterations through these two stages the Interactive Classifier will undertake.
Thus, interactive classification is an iterative process.  Some instances require many iterations to get good results.
Other instances do not.

## Ports

The interactive job has 5 input ports and 3 output ports.

### Input Ports

* **Preview Image:**
An image to be used in the GUI image preview window.
When the user clicks on a glyph in the GUI, the glyph's position is highlighted on this image.

* **Connected Components:**
A GameraXML file containing all of the glyphs to be classified.

* **Training Data:**
An optional GameraXML file containing existing training data for use in classifying glyphs.
This port is useful if you want to chain together multiple Interactive Classifier jobs.

* **Feature Selection:**
An optional GameraXML file specifying which features to use with Gamera.
This file can also specify the feature weights.

* **Class Names:**
An optional text file containing classes and subclasses. Each class name is separated by a new line. These will be rendered in the class tree when the Interactive Classifier is opened.
 

### Output Ports

* **Training Data:**
A GameraXML file containing all of the training data generated through manual glyph classification.
This output includes the data from the "Training Data" input port, if it exists.

* **Class Names:**
A text file containing all the classes and subclasses at the end of the classification.
This output includes the class names from the "Class Names" input port, if it exists.

* **Classified Glyphs:**
A GameraXML file containing the human-identified and machine-identified glyphs.


[[images/basic_workflow.png]]
###### Example of a basic Interactive Classifier workflow. More inputs can be added by right-clicking and selecting "ports". This workflow only requires an input image, which it will use as the preview as well as be sent to CC Analysis to generate the connected components.

## Automatic Classification Stage

The Automatic Classification Stage runs server-side in a Rodan Celery Worker.

The entire task runs in the `run_my_task()` function.
This task has five possible states: `IMPORT_XML`, `CLASSIFYING`, `GROUP_AND_CLASSIFY`, `EXPORT_XML` and `SAVE`.
There is a sixth, implicit state called `WAITING FOR INPUT`.
`WAITING FOR INPUT` is when the server is waiting for the user to finish the Manual Correction stage.

![State Diagram](https://raw.githubusercontent.com/DDMAL/Interactive-Classifier/develop/docs/images/state-diagram.png)

During `IMPORT_XML`, the glyphs from the Connected Components input port file are extracted and saved in an intermediate format within the Rodan job `settings` dictionary.
The Interactive Classifier then moves onto `WAITING FOR INPUT`.

During `WAITING FOR INPUT`, the user is doing Manual Correction through the web-based JavaScript GUI.
When they are done, they click "Submit Corrections and Re-Classify", "Finalize Classification and Save GameraXML", or "Group Glyphs and Reclassify".
Based on what the user clicks on, the Interactive Classifier enters `CLASSIFYING`, `GROUP_AND_CLASSIFY`, or `EXPORT_XML`, respectively.

The user can also click 'Undo All Changes'. This sends the Interactive Classifier back to the `IMPORT_XML` state at the very beginning and reset all the training data, page glyphs, and classes to their original states when the job was created.

During `SAVE`, the current state of the classifier glyphs, page glyphs, and class names are saved. If the user closes the browser without saving, the changes will not be displayed when the browser is opened again.

During `CLASSIFYING`, the data from the optional "Training Data" input port is used to train a Gamera classifier.
Then, human-identified glyphs from this job are used to further train the Gamera classifier.
Once the classifier is trained, the classifier is used to machine-classify the remaining glyphs.
The updated glyph states (with changed classes and confidences) are saved back into the `Settings` dictionary.
The Interactive Classifier goes back to `WAITING FOR INPUT`.

During `GROUP_AND_CLASSIFY`, the manually classified components are combined into a single grouped component. This grouped component is saved into the list of glyphs. Then we run a round of classification similar to that of `CLASSIFYING`. The Interactive Classifier goes back to `WAITING FOR INPUT`.

During `EXPORT_XML`, we save the results to the output ports and the Interactive Job is finished.


## Manual Correction Stage

The Manual Correction Stage runs client-side in a JavaScript application.
The application mostly follows the [Model-View-ViewModel](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel) design pattern.
MVVM means that Views have corresponding ViewModels.
ViewModels are models that maintain the state of the View.
So, we don't manage the state of these Views directly, but instead manage the state of the ViewModel.

When the Manual Correction Stage first begins, the Rodan server uses a single Django template to generate an HTML page.
This page has three important DOM elements: `#glyphs`, `#page`, and `#shortCodes`.
These three elements are populated with data.
When the JavaScript application starts, it extracts this data and then deletes the three DOM elements.
`#glyphs` contains all of the job glyphs.
`#page` contains the URL of the Preview Image input port.
`#shortCodes` contains a list of all of the glyph classes currently present in the job.