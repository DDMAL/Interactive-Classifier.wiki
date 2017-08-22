For classifiers that will be used in the OMR (Optical Music Recognition) workflow, glyph labels need to follow a specific format. They each have a superclass and at least one subclass. Each label uses a period '.' to  separate a superclass from a subclass. For example: neume.punctum.

### Pitches
Pitch finding works by finding the initial pitch, then relies on the glyph name to figure out the rest of the pitches. Neumes must be in the format of **neume.name.interval**. For example, this torculus is classified as **neume.torculus.2.3**. The original note first goes 'up' by 2, then 'down' by 3.

[[images/torculus_pitch_ex.png]]

### Neume Names
The letters 'u' and 'd' correspond to how many intervals 'up' and 'down' from the last note each subsequent note is found. The neumes should be in the following format:

punctum

virga

cephalus.d

clivis.d

epiphonus.u

podatus.u

porrectus.d.u

salicus.u.u

scandicus.u.u

torculus.u.d

ancus.d.d

scandicus.flexus.d

torculus.resupinus.u

More information about pitch finding can be found on their [github](https://github.com/DDMAL/aOMR) page, as well as in the paper [Automatic Pitch Recognition In Printed Square-Note Notation](http://ismir2011.ismir.net/papers/PS3-12.pdf).