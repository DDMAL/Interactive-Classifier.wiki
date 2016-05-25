The Interactive Classifier is an "Interactive Job" within Rodan.

The Interactive Classifier has two stages:

1. **Automatic Classification:**  During this stage, Gamera attempts to classify every glyph.  Gamera uses human-classified glyphs as training data.  Gamera loops through the remaining glyphs and guesses which class each glyph belongs to.  Each of these guesses has a "confidence" rating.
2. **Manual Correction:**  This stage launches a browser window running a client-side JavaScript application.  In this application, the user uses a GUI interface to make manual changes to the glyph classifications.