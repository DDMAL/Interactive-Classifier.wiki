### Working on the Interactive Classifier
The various files in the interactive classifier communicate with each other through radio calls (using backbone radio). Radio works by making a notification on a user named channel. In other files, radio can listen for this notification and take actions based on it.
#### To make a notification
RadioChannels.edit.trigger( someEvents.eventName, varA, varB...);
RadioChannels.edit specifies the channel where specific events are defined.
someEvents is a file while contains all events pertaining to something specific (for example glyphEvents pertains to glyphs).
The eventName is the specific notification name, (for example, selectGlyph).
The variables varA, varB are the variables passed to the listening function. (For example, a glyph model.)
#### To listen to a channel
this.listenTo(RadioChannels.edit, someEvents.eventName, function (varA, varB...){...});
The function is the action taken when notified. For example, the glyph event openGlyphEdit will be a function that opens glyphEdit with the given parameter.

### Working on the dev server
The file has to be put in the same directory as Rodan under the name Interactive-Classifier
In order for any changes in base.py to take effect, celery must be restarted with the following commands:
```
sudo supervisorctl
restart rodan-celery rodan
```

### Important Note
In the interactive.py file in Rodan, the following lines must exist in order for manual grouping and splitting to work. (Around line 139)
```
elif 'manual' in retval:
            runjob.interactive_timings.append({'post': time.time()})
            return Response(retval, status = status.HTTP_200_OK)
```