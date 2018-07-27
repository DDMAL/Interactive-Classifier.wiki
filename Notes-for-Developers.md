## Working on the Interactive Classifier
The frontend of the Interactive Classifier is in JavaScript and handles the on-screen events that the user sees.
The backend, contained in `base.py`, is where the data is stored and modified. The backend handles the automatic classification process by using functions from [Gamera](https://gamera.informatik.hsnr.de/).

The frontend and backend communicate through Ajax requests, which are found in `App.js`.

### Working on the frontend
The logic of the frontend is in the JavaScript files under `frontend/public/js/app`. The styling is in `frontend/public/js/css/style.scss`.

The various files in the interactive classifier communicate with each other through radio calls (using backbone radio). Radio works by making a notification on a user named channel. In other files, radio can listen for this notification and take actions based on it.

#### To make a notification
RadioChannels.edit.trigger( someEvents.eventName, varA, varB...);
RadioChannels.edit specifies the channel where specific events are defined.
someEvents is a file while contains all events pertaining to something specific (for example glyphEvents pertains to glyphs).
The eventName is the specific notification name, (for example, selectGlyph).
The variables varA, varB are the variables passed to the listening function. (For example, a glyph model.)
Example:
```javascript
RadioChannels.edit.trigger(GlyphEvents.openGlyphEdit, glyph);
```
#### To listen to a channel
this.listenTo(RadioChannels.edit, someEvents.eventName, function (varA, varB...){...});
The function is the action taken when notified. For example, the glyph event openGlyphEdit will be a function that opens glyphEdit with the given parameter.
Example:
```javascript
this.listenTo(RadioChannels.edit, GlyphEvents.openGlyphEdit, function (glyph){
		// event handler here
});
```

#### **Modify Settings Model**
There is a widget for creating and editing settings. If another settings window needs to be created for splitting or something else, this widget can be used. (This is what pops up when you click on group and reclassify)

It’s called the ModifySettingsViewModel. An example of this can be found in App.js. In order to use it, you must pass in a dictionary of two values, text and userOptions.

Text is simply the text that will be displayed.
UserOptions is a list of dictionaries of all the options the user can select.

Each dictionary in userOptions represents an option for the user to select. The first field is text, this is just a string which has the option name that is displayed.
The next is type, which can only take on one of the following values: “dropdown”, “input” or “checkbox”. Different specifications are then required that depend on the type. These specifications are described below:

**Dropdown**
A drop down menu. You must specify an options array. These are the options that the user can select in the dropdown menu. The first value will be the default. Ie- options : [12, 4, 0] or options: [‘Rodan’, ‘Gamera’]

**Input**
This is a field in which the user can input whatever they want. You must specify the default value. Ie- default: 42

**Checkbox**
No additional details are required. It simply returns true if the box is checked and false otherwise.


This is the example for grouping glyphs
```
userOptions: [
	 {"text": "Grouping Function", "type": "dropdown", "options": ["Bounding Box", "Shaped"]},
	 {"text": "Distance Threshold", "type": "input", "default": 4},
	 {"text": "Maximum Number of Parts per Group", "type": "input", "default": 4},
	 {"text": "Maximum Solvable Subgraph Size", "type": "input", "default": 16},
	 {"text": "Grouping Criterion", "type": "dropdown", "options": ["min", "avg"]}
	 ],
```
The model returns a dictionary “userArgs” with the results of what the user chose.
The key to the result of each option is the text field of the option.
Ie- userArgs["Grouping Function"], userArgs["Distance Threshold"], etc


### Working on the backend (base.py)

The Interactive Classifier class defines the input and output ports of the rodan job.
This is where you can change the type of number of possible inputs. The process starts in run_my_task.

Glyphs are sent to the backend in App.js via Ajax calls. In base.py, they first run through validate_my_user_input.

If any of the three buttons at the top (Re-Classify, Group and Re-Classify, or Finalize) was pressed, the program will continue on to run_my_task where the glyphs will be reclassified.

When glyphs are manually grouped/split in the front end, after validate_my_user_input the new glyphs are immediately returned. They are not yet saved in the back end and are simply displayed in the interactive classifier. The glyphs are saved when the user clicks on the Save button at the top or one of the three buttons in the dropdown menu (Re-Classify, Group, Finalize).


### Working on the dev server
The file has to be put in the same directory as Rodan under the name Interactive-Classifier
In order for any changes in base.py to take effect, celery must be restarted with the following commands:
```
sudo supervisorctl
restart rodan-celery
```

### Testing
The testing framework currently set up is [Jest](https://jestjs.io/). The tests are in `frontend/public/js/test`.


### Minified files
There are four minified files in `rodan_job/js/compiled`. Do not remove them from the `git` repository or add them to the `.gitignore` file.

When developing with `gulp`, these minified files are automatically generated to reflected all changes upon saving. However, the user running the Interactive Classifier on Rodan would not be generating these files.


### Important Note
In the interactive.py file in Rodan, the following lines must exist in order for manual grouping and splitting to work. (Around line 139)
```
elif 'manual' in retval:
            runjob.interactive_timings.append({'post': time.time()})
            return Response(retval, status = status.HTTP_200_OK)
```
