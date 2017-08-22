For classifiers that will be used in the OMR workflow, glyph labels need to follow a specific format. They each have a superclass and at least one subclass. (i.e neume.punctum)

### Pitches
Pitch finding works by finding the initial pitch, then relies on the glyph name to figure out the rest of the pitch. Neumes are in the format of neume.name.interval Each neume starts off with neume followed by a dot, then the name of the neume (and possibly more subclasses), then by the intervals it follows, denoted by integers. For example, this torculus is classified as neume.torculus.2.3. The original note first goes 'up' by 2, then 'down' by 3.

### Examples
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